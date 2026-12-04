# AArch64 Shared Library Project

## Target and Toolchain
- Host: x86_64 Ubuntu Linux
- Target: AArch64 Linux
- Cross-compiler: aarch64-linux-gnu-gcc
- GCC version: 11.4.0
- GNU Binutils version: 2.38

## Build Instructions
```bash
export CROSS_COMPILE=aarch64-linux-gnu-
make clean
make
