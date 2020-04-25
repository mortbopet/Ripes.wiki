# Building and Executing C programs with Ripes
Any processor model within Ripes which is *not* dependent on user-scheduled code is able to execute any executable compiled for the instruction set of which the processor model implements.  
The following sections walks through how a `.c` program may be compiled and subsequently executed in the simulator.

As an example program, refer to [ranpi.c](https://github.com/mortbopet/Ripes/blob/master/test/riscv-tests/ranpi.c). Note that a precompiled version of this program is bundled along with Ripes as one of the examples (within Ripes select `File->Load Example...->RanPI`).  
Notably, this program contains floating point operations whereas the simulated processor does not contain a floating point unit. Due to this (inferred by setting `-march=rv32im`, as seen below), the compiler will include [soft-float routines](https://gcc.gnu.org/onlinedocs/gccint/Soft-float-library-routines.html) implementing floating point operations through integer arithmetic.

## Toolchain
Initially, note that the RISC-V toolchain available through standard package repositories such as `gcc-7-riscv64-linux-gnu` will _not_ be able to produce files which are executable with the current version of Ripes, even if the `-march=rv32im` switch is used <sup>[1](#rv64tc)</sup>.

Ripes requires a bare-metal RISC-V toolchain, specifically `riscv64-unknown-elf-gcc`. This can be fetched from either:
* Download a prebuilt toolchain from [https://github.com/sifive/freedom-tools/releases](https://github.com/sifive/freedom-tools/releases) for your platform
* Or, if you prefer to build your own toolchain, follow the instructions [https://github.com/riscv/riscv-gnu-toolchain](https://github.com/riscv/riscv-gnu-toolchain) for building the newlib toolchain.  
**Note**: the toolchain must be built with `--enable-multilib` to enable targeting 32-bit RISC-V systems.

## Compiling a Program
Navigate to the `bin` directory of where the newly built RISC-V toolchain was installed.
To produce a compatible executable, the following flags are considered:
- `-march=rv32im`: Target ISA (RV32I + RV32M).
- `-mabi=ilp32`: ABI specification<sup>[2](#rvtcconv)</sup>. int, long, pointers are 32-bit. GPRs and the stack are used for parameter passing.
- `-s`: Strip symbol information from the binary. _(optional)_

A program may then be compiled:
> `./riscv64-unknown-elf-gcc -march=rv32im -mabi=ilp32 -s  foo.c -o a.out`

To verify the ELF file we may read the ELF header of the program. Of importance, we expect the following to be true:
```
> readelf -h a.out
ELF Header:
  Class:                             ELF32
  Data:                              2's complement, little endian
  OS/ABI:                            UNIX - System V
  Type:                              EXEC (Executable file)
  Machine:                           RISC-V
  Flags:                             0x0
```
Based on the internal ISA specification of the currently loaded processor, Ripes will perform its own verification to determine whether an input ELF file is compatible.

## Executing
If all went well, your compiled executable should be successfully loaded through the 'load file' dialog within Ripes, and the program may be executed like any other Ripes simulation.

## Printing, Memory Allocation and other Standard Library Functions
Many of the functions within the C standard library are dependent on system interaction for printing, file I/O, memory allocation etc. These functions work through the use of an `ecall` instruction together with a function parameter passed in the `a7` register. The semantics of many of the `ecall`s inferred through using the C standard library are **not** guaranteed to be implemented in the processors.

If printing is desired, it is recommended to implement a simple print function using the `ecall` functions [which are ensured to be implemented by our chosen processor](https://github.com/mortbopet/Ripes/wiki/Environment-calls).
An example of a simple string printing function could be:
```c
void prints(volatile char* ptr){ // ptr is passed through register a0
    asm("li a7, 4");
    asm("ecall");
}

int main() {
    char* str = "Hello world";
    prints(str);
    return 0;
}
```

If an executable is using standard library functions, and simulation in Ripes is showing unexpected results it is recommended to disassemble the compiled executable to investigate which `ecall` functions are used in the program:
> `./riscv64-unknown-elf-objdump --disassemble a.out > a_dis.text`

***
<a name="rv64tc">1</a>: It has been found that specifying `-march=rv32im` to the `gcc-7-riscv64-linux-gnu` toolchain will link to startup files containing instructions from the `C` ISA extension.

<a name="rvtcconv">2</a>: [RISC-V Toolchain Conventions](https://github.com/riscv/riscv-toolchain-conventions/blob/master/README.mkd)