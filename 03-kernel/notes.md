# Linux Kernel

Homework — The Linux Kernel

The goal: build your own Linux kernel for the Raspberry Pi 4, boot it on the board, and prove the running kernel is the one you compiled.

**Status:** the QEMU route is complete (kernel boots to a shell and prints the required outputs; see Step 9). The Raspberry Pi 4 route is not finished: the board does not reach a shell yet (see "Open issue").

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

## Step 9 — QEMU route: boot to a shell (complete)

**What:** boot the same kernel (`Image`, sha256 `3493b417...cb0c8`) and the busybox initramfs in QEMU's `virt` machine, and capture the serial log.
**Why:** the homework allows QEMU when no working board is available. The `virt` machine has a PL011 at `0x09000000` that Linux names `ttyAMA0`, so the console works without the Pi's pin problem. This proves the kernel, initramfs and command line work end to end.

**Changes:**
- Added `qemu-system-arm` to `docker/Dockerfile` (outside the course repo) and rebuilt `yocto-build:24.04`. QEMU is version 8.2.2.
- `-nic none` is needed: without it, QEMU looks for the `efi-virtio.rom` network ROM, which is not in the image. This disables the virtual network card; the boot does not need it.

```bash
docker run --rm -v /home/peva/yocto-course/work:/work yocto-build:24.04 bash -c \
  'cd /work && timeout 120 qemu-system-aarch64 -M virt -cpu cortex-a72 -smp 4 -m 1G \
   -nographic -nic none -kernel linux/arch/arm64/boot/Image \
   -initrd initramfs.cpio.gz -append "console=ttyAMA0 rdinit=/init" > /work/qemu-boot.log 2>&1 </dev/null'
```

`timeout` stops QEMU after 120 seconds. The exit code 124 is expected: the shell waits for input, so QEMU never exits by itself.

**Result:** the kernel boots and runs `/init`. The shell output is in `03-kernel/qemu-board-output.txt` (copied from the log):

```text
== peva initramfs ==
Linux (none) 7.4.0-rc7-v8-peva+ #1 SMP PREEMPT_DYNAMIC Mon Dec 21 11:38:21 UTC 2026 aarch64 GNU/Linux
Linux version 7.4.0-rc7-v8-peva+ (peva@6b462ecb7a01) (aarch64-linux-gnu-gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0, GNU ld (GNU Binutils for Ubuntu) 2.42) #1 SMP PREEMPT_DYNAMIC Mon Dec 21 11:38:21 UTC 2026
console=ttyAMA0 rdinit=/init
```

- `uname -a` shows the marker `7.4.0-rc7-v8-peva+` and `aarch64`.
- `/proc/version` shows the build date and the cross-compiler, `aarch64-linux-gnu-gcc 13.3.0`.
- `/proc/cmdline` shows the bootargs: `console=ttyAMA0 rdinit=/init`.
- `/bin/sh: can't access tty; job control turned off` is expected here: the serial console is not a full terminal, so job control is off. The shell still runs.
- The full log is in `03-kernel/qemu-boot.log` (190 lines). It contains no panic, Oops or BUG lines.

**Deviations from the homework text:**
- No `root=`: the initramfs is the root filesystem, so the command line has no root device.
- The QEMU route, not the Pi: checkpoints 1–4 and 6 apply; the Pi-specific DTB and SD card deployment (checkpoint 5) are covered by Steps 6–8 on the Pi route.
- The lecture used QEMU 11; this image has QEMU 8.2.2. The same `virt` machine works.

## Open issue

1. **The serial console is not reachable.** Output on the header pins comes from the mini-UART (`fe215040`), so the header pins are on the mini-UART. The PL011 (`fe201000`) is not reaching the pins, even though the device tree says it should (see item 3). Attempts A, B, C and E show the PL011 (`ttyAMA0`) is silent.
2. **The mini-UART console fails to register.** The kernel's `bcm2835-aux-uart` driver returns `-EINVAL`, so `ttyS0` never gets a shell. The cause is not known yet. Possible causes to check: the clock for the aux UART, or the device tree node for it.
3. **`disable-bt` is only partly active in the firmware device tree, and the PL011 is still silent.** On the board, `fdt print /aliases` on the firmware tree (`fdt_addr`) shows `serial0 = "/soc/serial@7e201000"` (PL011) and `serial1 = "/soc/serial@7e215040"` (mini-UART). The card's `config.txt` contains `dtoverlay=disable-bt`. Even so, the PL011 printed nothing (attempts B and C), while the mini-UART printed (attempt D). So the device tree is not the blocker. Likely causes to check next: the PL011 clock or baud setup, and whether the pins are muxed to the PL011.

**Overlay applied in U-Boot to our kernel DTB:** `fdt print /soc/serial@7e201000/bluetooth` shows `status = "disabled"`. So `disable-bt` works on our tree. Attempt E used this tree and the PL011 was still silent, so the device tree is not the cause. Hypothesis: GPIO14/15 are still on the mini-UART function, because pinctrl only runs when the PL011 driver probes, and earlycon does not probe. To test: read GPFSEL1 (`0xfe200004`) in U-Boot and set GPIO14/15 to ALT0 by hand before booting with `earlycon=pl011`.

**Test result:** `md.l 0xfe200004` read `0x00012000`, meaning GPIO14 and GPIO15 are both ALT5 (mini-UART). Then `mw.l 0xfe200004 0x00024000` (both pins to ALT0, the PL011) followed by `booti` with `earlycon=pl011,0xfe201000` printed nothing after the `booti` line. So the PL011 did not reach the pins. U-Boot's console is also lost after the switch, so the register could not be read back. Remaining causes, not yet checked: the PL011 clock is not running (the `uartclk` from firmware clock `0x13` is gated), the baud rate is wrong (`skip-init` means the kernel does not set it), or the pinmux write did not take effect. Next check: power-cycle and test the clock, for example `md.l` on the clock manager register, before writing the pinmux.

**Firmware tree, PL011 node (`fdt print /soc/serial@7e201000`):** `status = "okay"`, `pinctrl-0` set, `clocks` set, `skip-init` set (the kernel will not reinitialise the UART). The `bluetooth` child node is under the PL011 and has **no `status` property** (so it is enabled), with `compatible = "brcm,bcm43438-bt"`. In a tree where `disable-bt` worked, that node should be `status = "disabled"`. So Bluetooth is probably still enabled in this tree, even though `serial0` already points to the PL011. (The path `/soc/bluetooth` does not exist; the node is `/soc/serial@7e201000/bluetooth`.)

The lecture (Lecture 3, about 00:55 and 01:25 in the transcript) shows the same symptom: the kernel runs but the serial port is silent, and the fix involved the Bluetooth overlay, an explicit serial port name and saving the U-Boot environment.

## Still to do

- Pi route: fix the console so the board reaches a shell, then capture `uname -a`, `/proc/version` and `/proc/cmdline` from the board into `03-kernel/board-output.txt`.
- Pi route: finish the serial log.
- Optional: the modules homework and the Pi-side DTB deployment notes.
- Answer the checkpoint questions (tree choice, config check, cross-compile variables, artifacts, FAT partition, modules target) in this file.
