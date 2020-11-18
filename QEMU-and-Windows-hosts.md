## Dynamically-linked executable (not recommended)

As it turned out the simplest way to build Qemu for Windows is to cross-compile.
CentOS/RHEL/Fedora have all required MinGW packages (as compared to Debian/Ubuntu where only a small subset of MinGW packages is available).

The following packages must be installed for cross-compilation in CentOS 7:
```
yum install \
mingw-binutils-generic.x86_64 \
mingw-filesystem-base.noarch \
mingw64-binutils.x86_64 \
mingw64-cpp.x86_64 \
mingw64-crt.noarch \
mingw64-filesystem.noarch \
mingw64-gcc.x86_64 \
mingw64-gcc-c++.x86_64 \
mingw64-gettext.noarch \
mingw64-glib2.noarch \
mingw64-headers.noarch \
mingw64-libffi.noarch \
mingw64-pcre.noarch \
mingw64-pixman.noarch \
mingw64-pkg-config.x86_64 \
mingw64-termcap.noarch \
mingw64-win-iconv.noarch \
mingw64-winpthreads.noarch \
mingw64-zlib.noarch
```

Then configure Qemu as usual but add `--cross-prefix=x86_64-w64-mingw32-`:
```
./configure --target-list=arc-softmmu --cross-prefix=x86_64-w64-mingw32- --extra-ldflags="-s"
```

A couple of notes:
 1. `--cross-prefix` might be different for other Linux distros or MinGW flavors.
 2. `--extra-ldflags="-s"` is required to get sensible size of resulting binary (~7.5 MiB instead of ~450 MiB)

Once configured build as usual with `make`.

## Statically linked executable (recommended)

By default Qemu gets built as a dynamically-linked executable which in case of Windows host is quite inconvenient because there're quite a few libraries QEMU depends on and they are not installed on Windows machines normally like `libffi`, `pixman`, `glib`, `zlib` etc. The simplest solution is to build QEMU as a statically built executable so there're no dependencies at all. For that one just needs:

 1. Make sure static versions of MinGW components are installed in the system:
    ```
    sudo yum install \
    mingw64-gettext-static.noarch \
    mingw64-glib2-static.noarch \
    mingw64-headers.noarch \
    mingw64-libffi-static.noarch \
    mingw64-pcre-static.noarch \
    mingw64-pixman-static.noarch \
    mingw64-termcap-static.noarch \
    mingw64-win-iconv-static.noarch \
    mingw64-winpthreads-static.noarch \
    mingw64-zlib-static.noarch
    ```
 2. Add `--static` option on QEMU configuration, then then full configuration command-line is:
    ```
    ./configure --target-list=arc-softmmu --cross-prefix=x86_64-w64-mingw32- --extra-ldflags="-s" --static
    ```

Then when build as usual with `make`.