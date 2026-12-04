# PythonVM
### A Custom Virtual Machine, Assembler & Operating System Interface

PythonVM is a custom virtual machine written in Python, featuring its own instruction set architecture (ISA), assembly language, binary instruction encoding, register-based execution, and operating-system syscall interface.

The project explores how software executes at a lower level by implementing a custom execution environment rather than relying entirely on existing programming language runtimes.

## Overview

PythonVM consists of several interconnected components:

- **Assembler:** Converts custom assembly (`.vasm`) into executable binary (`.bin`) instructions.
- **Virtual Machine:** Decodes and executes binary instructions using a custom register-based architecture.
- **OS Logic:** Implements a syscall interface for input/output, string buffering, and graphics operations.
- **Framebuffer Viewer:** Receives framebuffer data over a local TCP connection and displays it using Pygame.

## Architecture

```text
                program.vasm
                     |
                     v
              +--------------+
              | assembler.py |
              +--------------+
                     |
                     v
                 program.bin
                     |
                     v
                +---------+
                |  vm.py  |
                +---------+
                     |
              +------+------+
              |             |
              v             v
        +-----------+  +-----------+
        | os_logic  |  | Registers |
        +-----------+  +-----------+
              |
       +------+------+
       |             |
       v             v
  String/Input   Framebuffer
                     |
                     v
                viewer.py
                     |
                     v
                Pygame Display
```

## Project Structure

```text
PythonVM/
│
├── assembler.py    # Assembly-to-binary compiler
├── color.py        # Grayscale palette utilities
├── hexword.py      # Opcode-to-hexadecimal utility
├── lib.vasm        # Assembly library
├── main.py         # Main execution entry point
├── os_logic.py     # OS syscall implementation
├── program.bin     # Generated binary executable
├── program.vasm    # Assembly source program
├── viewer.py       # Framebuffer visualization
├── vm.py           # Virtual machine execution engine
│
├── .gitattributes
├── .gitignore
└── readme.md
```

## Components

### 1. Assembler (`assembler.py`)

The assembler translates human-readable assembly instructions into the VM's binary instruction format.

It supports:
- Reading `.vasm` source files.
- Ignoring empty lines and comments.
- Resolving instructions through the VM's opcode dictionary.
- Encoding register operands and immediate values.
- Writing executable binary output.

Each instruction is encoded into six bytes:

| Offset | Size | Description |
|---|---:|---|
| 0–3 | 4 bytes | Opcode |
| 4 | 1 byte | First operand |
| 5 | 1 byte | Second operand |

The assembler uses the opcode definitions from `vm.py`, ensuring that assembly instructions correspond to the VM's supported instruction set.

### 2. Virtual Machine (`vm.py`)

The execution engine reads the assembled binary and processes instructions sequentially.

Its architecture includes:
- A program counter.
- A register dictionary.
- A stack.
- A binary instruction decoder.
- An instruction execution loop.
- A configurable maximum cycle count.

#### Instruction Set

| Instruction | Description |
|---|---|
| `load` | Loads an immediate value into a register. |
| `plus` | Adds two register values. |
| `take` | Subtracts one register value from another. |
| `keep` | Pushes a register value onto the stack. |
| `jump` | Performs a conditional relative jump. |
| `halt` | Terminates execution. |
| `copy` | Copies a value between registers. |

Arithmetic operations use modulo 256, providing 8-bit wrapping behavior.

### 3. Operating System Logic (`os_logic.py`)

The OS interface provides functionality that programs can access through reserved registers.

The syscall mechanism uses a register-based convention rather than requiring a dedicated syscall instruction.

#### Register Allocation

| Register | Function |
|---|---|
| R0–R239 | User-program registers |
| R240–R255 | OS-reserved registers |
| R248 | Graphics indexing mode |
| R249 | Pixel color |
| R250 | Pixel Y coordinate |
| R251 | Pixel X coordinate |
| R252 | Additional syscall argument |
| R253 | Primary syscall argument |
| R254 | Syscall identifier |
| R255 | Syscall activation flag |

#### Available System Calls

| ID | Operation | Description |
|---|---|---|
| 1 | Character Buffer | Appends a character to the OS string buffer. |
| 2 | Print Buffer | Prints the accumulated string. |
| 3 | User Input | Reads an integer into a specified register. |
| 4 | Draw Pixel | Writes a pixel into the framebuffer. |
| 5 | Framebuffer Server | Starts a local TCP server and transmits framebuffer data. |

The syscall handler resets R255 after processing an activated syscall.

### 4. Framebuffer Viewer (`viewer.py`)

The framebuffer viewer receives graphics data from the VM through a local TCP socket.

It uses:
- Python's `socket` module for communication.
- `struct` for decoding the framebuffer size header.
- Pygame for rendering.
- A custom grayscale palette from `color.py`.

#### Graphics Specifications

| Property | Value |
|---|---|
| Width | 127 pixels |
| Height | 127 pixels |
| Framebuffer size | 16,129 bytes |
| Color representation | Grayscale |
| Refresh target | 60 FPS |
| Server address | 127.0.0.1:9000 |

The server transmits an 8-byte framebuffer size header followed by the raw framebuffer data.

The viewer converts the received data into a Pygame surface and applies the grayscale palette.

### 5. Color Utilities (`color.py`)

Provides grayscale palette generation for Pygame.

The `make_palette()` function generates 128 grayscale entries, with RGB values increasing in increments of two.

The file also contains a separate color palette viewer for inspecting the available grayscale values.

### 6. Hexadecimal Utilities (`hexword.py`)

A small utility for converting four-character opcode words into hexadecimal representations.

For example:

```python
to_hex("load")
```

Produces:

```python
"load": "6c6f6164",
```

The utility also copies the generated output to the clipboard using `pyperclip`.

### 7. Main Entry Point (`main.py`)

The main execution script coordinates the assembler and virtual machine.

Running `main.py`:
1. Assembles `program.vasm` into `program.bin`.
2. Executes the resulting binary through the virtual machine.

This provides a single entry point for assembling and running programs.

## Installation

Python 3 is required.

Install the external dependencies:

```bash
pip install pygame pyperclip
```

The assembler, VM, and OS logic otherwise use Python's standard library.

## Running

Start the project:

```bash
python main.py
```

This automatically assembles and executes the source program.

### Running the Framebuffer Viewer

The viewer connects to `127.0.0.1:9000`.

Run it separately:

```bash
python viewer.py
```

For framebuffer visualization, the VM must execute syscall 5 to start the socket server. The viewer then connects to receive the framebuffer.

## Technical Concepts

PythonVM explores several areas of computer science and systems development:

- Custom instruction set architecture design.
- Assembly language and binary encoding.
- Virtual machine implementation.
- Register-based execution.
- Binary instruction decoding.
- Stack operations and conditional branching.
- Operating-system syscall conventions.
- Framebuffer graphics.
- TCP socket communication.
- Modular software architecture.

## Future Development

Potential areas of expansion include:

- Developing more advanced graphics capabilities.
- Adding memory protection and process isolation.
- Implementing syscall permissions and security boundaries.
- Improving execution validation and error handling.