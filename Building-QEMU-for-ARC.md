# Building QEMU for ARC

Build and install QEMU for system and user mode emulation:

```
git clone -b arc-2027.03 https://github.com/foss-for-mips-arc-processors/qemu
cd qemu
./configure \
    --target-list=arc-softmmu,arc32-softmmu,arc64-softmmu,arc-linux-user,arc32-linux-user,arc64-linux-user \
    --prefix=<your-installation-path> \
    --enable-debug \
    --enable-plugins \
    --disable-docs
make
make install
```
