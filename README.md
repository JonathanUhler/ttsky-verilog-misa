![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# MISA Tiny Tapeout Submission

This repository is the Tiny Tapeout shuttle submission for [MISA](https://github.com/JonathanUhler/MISA), an 8-bit instruction set and computer architecture built from the ground up.

For complete documentation of the project, its binary development toolchain, functional model, and hardware design, refer to [MISA - Minimal Instruction Set Architecture.pdf](https://github.com/JonathanUhler/MISA/blob/main/docs/MISA--Minimal-Instruction-Set-Architecture.pdf). Chapter 1 covers the instruction set architecture, Chapter 2 covers the toolchain usage, and Chapter 3 covers the hardware design (including the pin map, memory requirements, and boot process). An abridged "quickstart" version of the hardware documentation is also available in [docs/info.md](docs/info.md).

Most of the files in this respository are generated from the main MISA repo, and should not be
edited by hand. The Verilog source and `docs/info.md` are both built with `make tt` from the main
repo. Running `make tt-check` will confirm that this repo is up to date.
