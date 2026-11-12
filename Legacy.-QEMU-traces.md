# QEMU traces

Qemu provides a tracing infrastructure which may help in debugging or analysing what happens within a simulation cycle.

## ARC backend traces.

At this moment, there are two tracers added into ARC backend, one for MMU operations, and the other for exceptions. Here they are:

```c
# mmu.c
mmu_command(uint32_t address, const char *command, uint32_t pd0, uint32_t pd1) "[MMU] at 0x%08x, CMD=%s, PD0=0x%08x, PD1=0x%08x"

# helper.c
excp_info(uint32_t address, const char *name) "[IRQ] at 0x08, Exception=%s"
```

# Configuring QEMU for using traces.

1. Build with the 'simple' trace backend:

```
./configure --target-list=arc-softmmu --enable-trace-backends=simple
make
```

2. Create a file with the events you want to trace. For example:

events.trc:
```
mmu_command
excp_info
```

3. Run the virtual machine to produce a trace file:

```
qemu-system-arc --trace events=events.trc ... # your normal QEMU invocation
```

4. Pretty-print the binary trace file:

```
<qemu_src>/scripts/simpletrace.py <qemu_src>/target/arc/trace-events trace-* # Override * with QEMU <pid>
```

# GDBStub Alternative

Since QEMU has a GDBStub, it is always possible to automate GDB to collect some information for us.

An example of such automation is to only trace instructions running inside a function. Example script [here](https://github.com/foss-for-synopsys-dwc-arc-processors/qemu/files/13487264/label_trace.py.txt).


## References
More info about traces in:
- QEMU source dir docs/devel/tracing.txt;
- [Tracing with QEMU](https://rwmj.wordpress.com/2016/03/17/tracing-qemu-guest-execution/)
- [Tracing Linux kernel](https://github.com/cirosantilli/linux-kernel-module-cheat#tracing)
