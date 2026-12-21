# Linux Kernel

Homework — The Linux Kernel

The goal: build your own Linux kernel for the Raspberry Pi 4, boot it on the board, and prove the running kernel is the one you compiled.

**Status: not finished.** The kernel is built and deployed, but the board does not reach a shell yet (see "Open issue" at the end).

## Step 0 — Branch

**What:** create `hw03` from the `l3-homework` branch of the course repo.
**Why:** the lecture 3 task files live there, and the homework needs its own branch.

```bash
git fetch upstream
git switch -c hw03 --no-track upstream/l3-homework
mkdir -p 03-kernel
```

## Step 1 — Gate 1: U-Boot reads the SD card

**What:** check that the Pi still boots to U-Boot and can read the card from hw02.
**Why:** if U-Boot cannot read the card, the kernel cannot be loaded, so this is the first pass/fail check.

Run this in a new shell:

```bash
cd ~/yocto-course && ./run.sh picocom -b 115200 /dev/ttyACM0
```

Then power on the Pi, press a key to stop autoboot, and run the commands:

```bash
U-Boot> mmc list
mmc@7e300000: 0
mmc@7e340000: 1
U-Boot> mmc dev 1
switch to partitions #0, OK
mmc1 is current device
U-Boot> ls mmc 1:1
            overlays/
  2235008   start4.elf
     5366   fixup4.dat
    40888   bcm2711-rpi-4-b.dtb
   939472   u-boot.bin
       65   config.txt

5 file(s), 1 dir(s)

U-Boot> printenv kernel_addr_r fdt_addr_r ramdisk_addr_r pxefile_addr_r
kernel_addr_r=0x00080000
fdt_addr_r=0x05600000
ramdisk_addr_r=0x05700000
pxefile_addr_r=0x05500000
U-Boot> printenv fdt_addr
fdt_addr=3af05750
```

**Result:** passed. Card is `mmc 1`. The firmware device tree is at `fdt_addr` (`0x3af05750`).

## Step 2 — Kernel source

**What:** clone the Raspberry Pi kernel branch `rpi-7.4.y` (shallow) inside the course container.
**Why:** the Raspberry Pi tree carries Pi 4 drivers and device trees that are not yet in mainline, so it is the right source for this board.

```bash
docker run --rm -v /home/peva/yocto-course/work:/work yocto-build:24.04 bash -c \
  'cd /work && git clone --depth=1 --branch rpi-7.4.y https://github.com/raspberrypi/linux.git linux'
```

**Result:** commit `aec4d09eb` (`wifi: brcmfmac: clear a group key slot...`). `arch/arm64/configs/bcm2711_defconfig` is present.

## Step 3 — Configure and name the kernel

**What:** apply `bcm2711_defconfig` and append `peva` to the version string.
**Why:** the defconfig is the Pi 4 baseline. `CONFIG_LOCALVERSION` replaces its value rather than appending, so the original `-v8` is kept and `-peva` is added to it.

```bash
export ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
make bcm2711_defconfig
grep '^CONFIG_LOCALVERSION=' .config          # -v8
./scripts/config --set-str CONFIG_LOCALVERSION "-v8-peva"
make olddefconfig
grep -E '^CONFIG_(LOCALVERSION|BLK_DEV_INITRD|DEVTMPFS)=' .config
make prepare
make -s kernelrelease
make savedefconfig
cp defconfig /work/yocto-introduction-course/03-kernel/bcm2711_peva_defconfig
```

**Result:**
- `CONFIG_LOCALVERSION="-v8-peva"`, `CONFIG_BLK_DEV_INITRD=y`, `CONFIG_DEVTMPFS=y`.
- `kernelrelease` is `7.4.0-rc7-v8-peva+`. The `+` is added by the build because the git tree is dirty; it is expected.
- The first `kernelrelease` call printed a stale value (`-v8+`). `make prepare` refreshed it.
- The minimal defconfig is 1794 lines, saved as `03-kernel/bcm2711_peva_defconfig`.

## Step 4 — Build the kernel, modules and DTBs

**What:** cross-compile `Image`, the modules and the DTBs, then check the result and stage the modules.
**Why:** `Image` is the file that boots; `*.ko` modules must come from the same build as the kernel; the DTB describes the board to the kernel.

```bash
make -j$(nproc) Image modules dtbs > /work/l3-build.log 2>&1
file arch/arm64/boot/Image
sha256sum arch/arm64/boot/Image
make modules_install INSTALL_MOD_PATH=/work/rpi4-modules INSTALL_MOD_STRIP=1
```

**Result:**
- Build exit 0, no errors, log in `03-kernel/l3-build.log`.
- `Image` is `ARM64 boot executable Image`, 31582720 bytes. `strings` shows `Linux version 7.4.0-rc7-v8-peva+`.
- sha256 `3493b417204bcc654fddd1f45fa6c92ef8c0cb46f6c9d191455328ee7cacb0c8`, saved in `03-kernel/Image.sha256`.
- `bcm2711-rpi-4-b.dtb` built, 56655 bytes.
- `modules_install` exit 0: 1922 `.ko` files, `modules.dep` present.

## Step 5 — Busybox initramfs

**What:** build a static arm64 busybox and pack it as an initramfs with an `init` script.
**Why:** the kernel needs a first program to run. Without a root filesystem, a static busybox shell is the smallest thing that can give `uname -a` output on the board.

**Issues** (busybox 1.37.0, `make defconfig` then `CONFIG_STATIC=y`):
- `CONFIG_SHA1_HWACCEL` and `CONFIG_SHA256_HWACCEL` turned off: these are x86-only and failed to compile for arm64.
- `CONFIG_TC` turned off: `tc.c` fails to compile against the headers in the image; the initramfs does not need it.

```bash
make -j4 CROSS_COMPILE=aarch64-linux-gnu-
make CROSS_COMPILE=aarch64-linux-gnu- CONFIG_PREFIX=/work/initramfs install
# /work/initramfs/init runs: mount proc, sys, devtmpfs; uname -a; cat /proc/version; cat /proc/cmdline; exec /bin/sh
find . | sudo cpio -o -H newc -R 0:0 | gzip > /work/initramfs.cpio.gz
```

**Result:** `busybox` is `ARM aarch64, statically linked`. `initramfs.cpio.gz` is 1192217 bytes and contains `init`, `bin/sh` and `dev/console`.

## Step 6 — Dockerfile fix (course image)

**What:** add `kmod`, `cpio` and `libc6-dev-arm64-cross` to `docker/Dockerfile`, then rebuild `yocto-build:24.04`.
**Why:** I checked the image and these were missing: `depmod` (from `kmod`, needed for `modules_install` and `modprobe`), `cpio` (for the initramfs), and the arm64 C headers (for busybox). The Dockerfile is in `~/yocto-course/docker/`, outside the course repo, so it is not part of this commit.

```bash
docker build -t yocto-build:24.04 ~/yocto-course/docker
```

**Result:** `depmod`, `cpio` and `libc6-dev-arm64-cross` are present after the rebuild.

## Step 7 — Copy the boot files to the SD card

**What:** copy `Image`, the kernel DTB (as `k-bcm2711-rpi-4-b.dtb`) and the initramfs to the FAT partition of the card.
**Why:** U-Boot reads the files from the FAT boot partition. The U-Boot device tree (`bcm2711-rpi-4-b.dtb`) was left unchanged.

```bash
udisksctl mount -b /dev/sda1          # already mounted at /run/media/peva/2CB5-BB66
cp .../arch/arm64/boot/Image $D/Image
cp .../arch/arm64/boot/dts/broadcom/bcm2711-rpi-4-b.dtb $D/k-bcm2711-rpi-4-b.dtb
cp /work/initramfs.cpio.gz $D/
sync && udisksctl unmount -b /dev/sda1
```

**Result:** checksums of the copies match the sources. The card is `sda` (59.5G, removable), the same card as in hw02.

## Step 8 — Boot and serial capture

**What:** load the kernel, initramfs and DTB from U-Boot and boot. Serial output was captured to `03-kernel/serial-boot.log`.
**Why:** this is the proof the homework asks for: the serial log, then `uname -a` from the board.

```bash
cd ~/yocto-course && ./run.sh picocom -b 115200 -g /work/yocto-introduction-course/03-kernel/serial-boot.log /dev/ttyACM0
```

Boot commands used at `U-Boot>` (four attempts, all after a power cycle):

| Attempt | Device tree | Bootargs | Result |
|---|---|---|---|
| A | our kernel DTB + `disable-bt.dtbo` applied with `fdt apply` | `console=ttyAMA0,115200 rdinit=/init` | kernel starts, no output |
| B | firmware DTB (`fdt_addr`) | `console=ttyAMA0,115200 rdinit=/init` | kernel starts, no output |
| C | firmware DTB | `console=ttyAMA0,115200 earlycon=pl011,0xfe201000 rdinit=/init` | no output |
| D | firmware DTB | `console=ttyS0,115200 earlycon=uart8250,mmio32,0xfe215040 rdinit=/init` | full kernel log, then error (below) |
| E | our kernel DTB + overlay (as in A) | `console=ttyAMA0,115200 earlycon=pl011,0xfe201000 rdinit=/init` | no output |

Attempt D is the important one. The kernel boots and logs, and the early console prints on the mini-UART. The final lines are:

```text
[    0.000000] earlycon: uart8250 MMIO32:0x00000000fe215040 (options '')
[    0.000000] Kernel command line: console=ttyS0,115200 earlycon=uart8250,mmio32,0xfe215040 rdinit=/init
[    1.035829] bcm2835-aux-uart fe215040.serial: error -EINVAL: unable to register 8250 port
```

**Result:** not finished. No shell prompt, so `uname -a`, `/proc/version` and `/proc/cmdline` are not captured yet.

## Open issue

1. **The serial console is not reachable.** Output on the header pins comes from the mini-UART (`fe215040`), so Bluetooth still holds the PL011 (`fe201000`). Attempts A, B, C and E show the PL011 (`ttyAMA0`) is silent.
2. **The mini-UART console fails to register.** The kernel's `bcm2835-aux-uart` driver returns `-EINVAL`, so `ttyS0` never gets a shell. The cause is not known yet. Possible causes to check: the clock for the aux UART, or the device tree node for it.
3. **`disable-bt` is not confirmed to be active.** On the host, applying `disable-bt.dtbo` to the kernel DTB moves `serial0` from the mini-UART to the PL011. On the board, the firmware device tree was used in attempt B and the PL011 stayed silent, so I have not confirmed which tree the board actually uses.

The lecture (Lecture 3, about 00:55 and 01:25 in the transcript) shows the same symptom: the kernel runs but the serial port is silent, and the fix involved the Bluetooth overlay, an explicit serial port name and saving the U-Boot environment.

## Still to do

- Fix the console so the board reaches a shell.
- Capture `uname -a`, `/proc/version` and `/proc/cmdline` from the board into `03-kernel/board-output.txt`.
- Finish the serial log and check the sha256 of `Image`.
- Answer the checkpoint questions (tree choice, config check, cross-compile variables, artifacts, FAT partition, modules target) in this file.
