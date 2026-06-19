# Arquitectura del emulador CHIP-8

## Visión general

CHIP-8 es un lenguaje de programación interpretado diseñado a mediados de los 70 para facilitar el desarrollo de videojuegos en microcomputadoras de 8 bits. Este proyecto implementa un intérprete (emulador) en Java que ejecuta ROMs CHIP-8 originales y renderiza la salida en consola.

## Diagrama de componentes

```
┌─────────┐        carga ROM        ┌──────────┐
│  Main   │ ──────────────────────► │  Memory  │
│         │                         │ 4096 B   │
│  ciclo  │   fetch / write         └──────────┘
│  F-D-E  │ ◄──────────────────────►     ▲
└─────────┘                         read │ write
     │                                   │
     │  crea / usa                ┌──────┴───────┐
     ▼                            │     Cpu      │
┌──────────┐   setPixel /         │  registros   │
│  Screen  │ ◄──────────────────► │  + opcodes   │
│  64×32   │   getPixel           └──────────────┘
└──────────┘
```

## Clases

### `Memory`

Modela los 4 096 bytes del espacio de direcciones CHIP-8.

| Elemento | Detalle |
|---|---|
| `addressSpace` | `int[4096]`, cada celda almacena un byte (0–255). |
| `START = 0x200` | Dirección de inicio de los programas de usuario. |
| `END = 0xFFF` | Última dirección accesible. |
| `FONT_SPRITES` | 80 bytes (16 dígitos hex × 5 bytes) cargados en 0x000–0x04F al construir. |
| `loadRom(InputStream)` | Escribe el binario del ROM byte a byte desde 0x200. |
| `read(addr)` | Devuelve el byte enmascarado con `& 0xFF`. |
| `write(addr, value)` | Escribe un byte validando rango con `assert`. |
| `getFontSpriteAddress(font)` | Devuelve `font * 5` (cada sprite ocupa 5 bytes). |

### `Screen`

Representa el framebuffer monocromo de 64 × 32 píxeles.

| Elemento | Detalle |
|---|---|
| `WIDTH = 64`, `HEIGHT = 32` | Resolución estándar CHIP-8. |
| `pixels` | `boolean[64][32]`: `true` = píxel encendido. |
| `clear()` | Apaga todos los píxeles (instrucción `00E0`). |
| `getPixel(x, y)` | Retorna `1` si encendido, `0` si apagado. |
| `setPixel(x, y)` | Invierte el estado del píxel (XOR). Si antes estaba encendido se apaga, y viceversa. |

### `Cpu`

Núcleo del intérprete. Contiene todos los registros y la lógica de decodificación de instrucciones.

**Registros:**

| Registro | Bits | Descripción |
|---|---|---|
| `v[0]`–`v[F]` | 8 | Registros de propósito general (V0–VF). VF actúa como flag (carry, borrow, colisión). |
| `i` | 16 | Registro de dirección (usualmente 12 bits efectivos). |
| `pc` | 16 | Contador de programa; apunta a la instrucción actual. Inicia en `0x200`. |
| `sp` | 8 | Puntero de pila; apunta al nivel superior de `stack`. |
| `stack[16]` | 16 c/u | Almacena direcciones de retorno de subrutinas. |
| `dt` | 8 | Delay timer: se decrementa a 60 Hz hasta llegar a 0. |
| `st` | 8 | Sound timer: activa el buzzer mientras sea > 0; también decrementa a 60 Hz. |

**Métodos principales:**

- `fetch()`: Lee dos bytes de `pc` y `pc+1` y los combina en un opcode de 16 bits.
- `decodeAndExecute(int opcode)`: Decodifica y ejecuta el opcode mediante un `switch` jerárquico sobre los nibbles del opcode.
- `getRandomByte()`: Genera un byte aleatorio (0–255) para la instrucción `Cxkk`.

### `Main`

Punto de entrada de la aplicación. Orquesta la inicialización y el ciclo principal.

1. Instancia `Memory`, `Screen` y `Cpu`.
2. Carga el ROM `roms/IBM` en memoria.
3. Ejecuta hasta 1 000 000 ciclos del ciclo fetch-decode-execute.
4. Imprime el estado final de la pantalla en consola: `X` = píxel encendido, espacio = apagado.

---

## Ciclo fetch-decode-execute

El ciclo es la unidad de ejecución básica del intérprete. En este proyecto se ejecuta de forma síncrona en un bucle `while`.

```
┌─────────────────────────────────────────────────────────┐
│                    Ciclo principal (Main)                │
│                                                         │
│  ┌──────────┐    ┌──────────────┐    ┌───────────────┐  │
│  │  FETCH   │───►│   DECODE     │───►│    EXECUTE    │  │
│  │          │    │              │    │               │  │
│  │ Lee 2    │    │ Switch sobre │    │ Actualiza     │  │
│  │ bytes en │    │ nibble alto  │    │ registros,    │  │
│  │ pc,pc+1  │    │ del opcode   │    │ memoria,      │  │
│  │          │    │              │    │ pantalla o pc │  │
│  └──────────┘    └──────────────┘    └───────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Fase 1 — Fetch

```java
// Cpu.java
public int fetch() {
    return (memory.read(pc) << 8) | memory.read(pc + 1);
}
```

Se leen dos bytes consecutivos de memoria en `pc` y `pc+1` y se ensamblan en un entero de 16 bits. El PC **no se incrementa** en `fetch()`; cada instrucción lo avanza en `+2` dentro de `decodeAndExecute`.

### Fase 2 — Decode

```java
public void decodeAndExecute(int opcode) {
    switch (opcode & 0xF000) { // nibble más significativo
        case 0x0000 -> { ... }
        case 0x1000 -> { ... }
        // ...
    }
}
```

El nibble más significativo determina el grupo de instrucción. Algunos grupos (`0x0`, `0x8`, `0xE`, `0xF`) tienen un segundo nivel de switch sobre nibbles internos para distinguir variantes.

### Fase 3 — Execute

Cada rama del switch modifica el estado del sistema: actualiza registros `v[]`, `i`, `pc`, `sp`, `stack`, los timers, escribe en memoria o dibuja en pantalla. Al finalizar, `pc` queda apuntando a la siguiente instrucción (generalmente `pc += 2`).

---

## Instrucciones implementadas

| Opcode | Mnemónico | Descripción |
|---|---|---|
| `00E0` | CLS | Limpia la pantalla. |
| `00EE` | RET | Retorna de subrutina. |
| `1nnn` | JP addr | Salta a la dirección `nnn`. |
| `2nnn` | CALL addr | Llama a subrutina en `nnn`. |
| `3xkk` | SE Vx, byte | Salta si `Vx == kk`. |
| `4xkk` | SNE Vx, byte | Salta si `Vx != kk`. |
| `5xy0` | SE Vx, Vy | Salta si `Vx == Vy`. |
| `6xkk` | LD Vx, byte | `Vx = kk`. |
| `7xkk` | ADD Vx, byte | `Vx = Vx + kk` (sin carry). |
| `8xy0` | LD Vx, Vy | `Vx = Vy`. |
| `8xy1` | OR Vx, Vy | `Vx = Vx OR Vy`. |
| `8xy2` | AND Vx, Vy | `Vx = Vx AND Vy`. |
| `8xy3` | XOR Vx, Vy | `Vx = Vx XOR Vy`. |
| `8xy4` | ADD Vx, Vy | `Vx = Vx + Vy`; `VF = carry`. |
| `8xy5` | SUB Vx, Vy | `Vx = Vx - Vy`; `VF = NOT borrow`. |
| `8xy6` | SHR Vx | `Vx >>= 1`; `VF = bit 0 previo`. |
| `8xy7` | SUBN Vx, Vy | `Vx = Vy - Vx`; `VF = NOT borrow`. |
| `8xyE` | SHL Vx | `Vx <<= 1`; `VF = bit 7 previo`. |
| `9xy0` | SNE Vx, Vy | Salta si `Vx != Vy`. |
| `Annn` | LD I, addr | `I = nnn`. |
| `Bnnn` | JP V0, addr | `PC = nnn + V0`. |
| `Cxkk` | RND Vx, byte | `Vx = random() AND kk`. |
| `Dxyn` | DRW Vx, Vy, n | Dibuja sprite de `n` bytes desde `I` en `(Vx,Vy)`. Wrap-around. `VF = 1` si hay colision. |
| `Fx07` | LD Vx, DT | `Vx = dt`. |
| `Fx15` | LD DT, Vx | `dt = Vx`. |
| `Fx18` | LD ST, Vx | `st = Vx`. |
| `Fx1E` | ADD I, Vx | `I = I + Vx`. |
| `Fx29` | LD F, Vx | `I = direccion del sprite del digito Vx`. |
| `Fx33` | LD B, Vx | Guarda BCD de `Vx` en `I`, `I+1`, `I+2`. |
| `Fx55` | LD [I], Vx | Guarda V0–Vx en memoria desde `I`. |
| `Fx65` | LD Vx, [I] | Carga V0–Vx desde memoria en `I`. |

---

## Limitaciones conocidas

- **Teclado no implementado:** las instrucciones `Ex9E` (SKP), `ExA1` (SKNP) y `Fx0A` (LD Vx, K) estan declaradas en el switch pero sin implementacion. Ninguna entrada de usuario es posible en el estado actual.
- **Ciclo fijo:** el bucle principal ejecuta exactamente 1 000 000 iteraciones sin temporizado real. No hay sincronizacion a 60 Hz ni control de velocidad de CPU.
- **Salida por consola:** la pantalla se imprime como texto ASCII al finalizar el ciclo; no existe renderizado en tiempo real ni ventana grafica.
- **Timers no decrementados:** `dt` y `st` se pueden leer y escribir, pero no existe un hilo o mecanismo que los decremente a 60 Hz durante la ejecucion.
- **ROM hardcodeada:** la ruta `roms/IBM` esta fija en `Main.java`.
