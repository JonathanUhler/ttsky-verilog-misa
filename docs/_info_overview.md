## Overview

Minimal Instruction Set Architecture (MISA) is, as the name suggests, a small ISA. MISA was built
from the ground up as an educational project to learn more about ISA design, computer architecture,
programming languages, and formal methods.

The instruction set architecture features:

- A 16x8 general-purpose register file with one hard-wired zero register.
- A (up to) 16x16 special register file for control and status values.
- 16 instruction mnemonics covering arithmetic and bitwise operations, memory access, special
  register access, and conditional branching.
- A (up to) 16-bit address space.
- Optional architecture extensions to provide support for system calls, external interrupts, and
  an unprivileged user mode with a basic MPU.
  
The project also includes a complete toolchain for binary development, including an assembler with
preprocessor support, a linker, and implementations of `ar`, `objdump`, and `nm`. Development
support is provided through a Lean4 reference model of the architecture, and a GDB-style debugger.

The main GitHub repository for this project is [JonathanUhler/MISA](https://github.com/JonathanUhler/MISA). The Tiny Tapeout repo, [JonathanUhler/ttsky-verilog-misa](https://github.com/JonathanUhler/ttsky-verilog-misa), is only used for submission and is mostly populated programmatically from the
Amaranth (hardware) and Quarto (documentation) source in the main repo.

The project is documented in detail in the [ISA and hardware manual](https://github.com/JonathanUhler/MISA/blob/main/docs/MISA--Minimal-Instruction-Set-Architecture.pdf). The hardware details from the
manual are repeated here for convenience. `misa-hw` refers to the Amaranth hardware implementation
that gets elaborated to Verilog in the Tiny Tapeout repo.
