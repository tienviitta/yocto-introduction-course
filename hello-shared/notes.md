# Build notes

- Toolchain: `aarch64-linux-gnu-gcc` 13.3.0 (Ubuntu 13.3.0-6ubuntu2~24.04.1).
- Build command, from this directory: `export CROSS_COMPILE=aarch64-linux-gnu-; make clean && make`.
  The clean build transcript is in `build.log`.
- The `-fPIC` option generates position-independent code, allowing the shared
  library to be loaded at different addresses without fixed-address references.
- Successful compilation on this PC does not make the executable runnable
  here: the output is AArch64, while the development host is x86_64.
- `hello` records `libmessage.so` in its `NEEDED` entries. `print_message` is
  undefined in `hello` and defined in `libmessage.so`.
- `libmessage.so` needs `libc.so.6` for output. Its symbol table shows
  `puts@GLIBC_2.17`; GCC optimized the newline-terminated `printf` call to
  `puts`.
- Runtime loader: `hello` has an `$ORIGIN` RUNPATH, so the loader looks for
  `libmessage.so` in the same directory as the executable.
- Link order matters: place `main.o` before `-lmessage` because GNU ld
  processes libraries left to right.