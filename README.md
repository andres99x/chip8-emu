# CHIP-8 Emulator

A CHIP-8 interpreter written in Java. It emulates the original CHIP-8 virtual machine, including its CPU, memory, and display, allowing you to run classic CHIP-8 ROMs.

## Requirements

- Java 17
- Maven 3.x

## Build

```bash
mvn package
```

This produces `target/chip8-0.0.1-SNAPSHOT.jar`.

## Run

```bash
java -jar target/chip8-0.0.1-SNAPSHOT.jar <path-to-rom>
```

### Example with the included IBM ROM

```bash
java -jar target/chip8-0.0.1-SNAPSHOT.jar roms/IBM
```

## Project structure

| Class | Responsibility |
|-------|----------------|
| `Main` | Entry point — loads the ROM and starts the emulator loop. |
| `Cpu` | Decodes and executes CHIP-8 opcodes; manages registers, stack, and timers. |
| `Memory` | Wraps the 4 KB address space and handles read/write operations. |
| `Screen` | Renders the 64×32 pixel display and handles sprite drawing. |
