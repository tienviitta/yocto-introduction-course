# Build notes

- Toolchain: `aarch64-linux-gnu-gcc` 13.3.0 (Ubuntu 13.3.0-6ubuntu2~24.04.1).
- Build command, from this directory: `export CROSS_COMPILE=aarch64-linux-gnu-; make clean && make`.
  The clean build transcript is in `build.log`.
- Runtime loader: `hello` has an `$ORIGIN` RUNPATH, so the loader looks for
  `libmessage.so` in the same directory as the executable.
- Currently I don't have the exact environment required for this course but will have most probably it next week.