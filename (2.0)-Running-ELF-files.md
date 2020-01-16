**This document is related to Ripes v2.0 and is currently in-progress**


## Toolchain
Initially, note that the RISC-V toolchain available through standard package repositories such as `gcc-7-riscv64-linux-gnu` will _not_ be able to produce files which are executable with the current version of Ripes, even if the `-march=rv32im` switch is used <sup>[1](#rv64tc)</sup>.

Follow the instructions [https://github.com/riscv/riscv-gnu-toolchain](https://github.com/riscv/riscv-gnu-toolchain) for building the newlib toolchain. **Remember** to build with `--enable-multilib` to enable targetting 32-bit RISC-V systems.

## Compiling a Program

**standard output?**

## Running


***
<a name="rv64tc">1</a>: It has been found that specifying `-march=rv32im` to the `gcc-7-riscv64-linux-gnu` toolchain will link to startup files containing instructions from the `C` ISA extension.