# Running baremetal applications

You can build baremetal applications using GNU toolchains for ARC and run them using QEMU.
Here is an example for running of ARC HS binaries built with [Picolibc-based toolchain](https://github.com/foss-for-mips-arc-processors/toolchain/releases):

```shell
arc-gf-elf-gcc -mcpu=hs38 -specs=picolibc.specs --oslib=semihost --crt0=semihost hello.c -o hello.elf
qemu-system-arc -M arc-sim -cpu archs -nographic -serial stdio -monitor none -semihosting -kernel hello.elf
```

Build and run a baremetal program using Picolibc toolchain for HS5x:

```shell
arc64-gf-elf-gcc -mcpu=hs5x -specs=picolibc.specs --oslib=semihost --crt0=semihost hello.c -o hello.elf
qemu-system-arc32 -M arc-sim -cpu hs5x -nographic -serial stdio -monitor none -semihosting -kernel hello.elf
```

Build and run a baremetal program using Picolibc toolchain for HS6x:

```shell
arc64-gf-elf-gcc -mcpu=hs6x -specs=picolibc.specs --oslib=semihost --crt0=semihost hello.c -o hello.elf
qemu-system-arc64 -M arc-sim -cpu hs6x -nographic -serial stdio -monitor none -semihosting -kernel hello.elf
```

# Running Linux

Check a [Building Linux for nSIM guide](https://foss-for-mips-arc-processors.github.io/documentation/latest/linux/simulators/nsim/) and
build Linux images for ARC targets.

You can run a Linux kernel for HS4x this way:

```shell
qemu-system-arc -M virt -cpu archs -display none -nographic -monitor none -kernel vmlinux
```

You can run a Linux kernel for HS5x this way:

```shell
qemu-system-arc32 -M virt -cpu hs5x -display none -nographic -monitor none -kernel loader
```

You can run a Linux kernel for HS6x this way:

```shell
qemu-system-arc64 -M virt -cpu hs6x -display none -nographic -monitor none -kernel loader
```