# Plan: Lecture 3 — build and boot your own Pi 4 kernel

Goal: boot a kernel you built (`uname -r` ends in `-v8-peva`) on your Pi 4 and collect the evidence. The Pi runs a tiny busybox initramfs, so no extra partition is needed.

Where to run: **[host]** = a normal shell on um790. **[container]** = a shell started with `~/yocto-course/run.sh` (`/work` = `~/yocto-course/work`).
Repo: `~/yocto-course/work/yocto-introduction-course`. Deliverables go in `03-kernel/`.
Stop rule: if Gate 1 or Gate 2 fails, stop; the homework is not possible on your board.

## Step 0 — Branch and this file [host]
```bash
cd ~/yocto-course/work/yocto-introduction-course
git fetch upstream
git switch -c hw03 --no-track upstream/l3-homework
mkdir -p 03-kernel
```
Save this plan as `plan.md` in the repo root.

## Step 1 — Gate 1: the Pi still reaches U-Boot
1. [host] `cd ~/yocto-course && ./run.sh picocom -b 115200 /dev/ttyACM0`
2. Power on the Pi, press a key to stop autoboot.
3. At `U-Boot>` run:
   ```
   mmc list
   mmc dev 1
   ls mmc 1:1
   printenv kernel_addr_r fdt_addr_r ramdisk_addr_r pxefile_addr_r
   ```
   Pass: `ls` shows `u-boot.bin`, `config.txt`, `overlays`. Write down the four addresses.
4. Exit picocom with `C-a C-x`.

## Step 2 — Get the source [container]
```bash
git ls-remote --heads https://github.com/raspberrypi/linux 'rpi-*.y' | sed 's|.*refs/heads/||' | sort -V | tail -5
export KREF=<assigned branch/tag, else newest rpi-6.x.y>
cd /work
git clone --depth=1 --branch "$KREF" https://github.com/raspberrypi/linux.git linux
cd linux && git rev-parse HEAD
```
Note the commit hash for `notes.md`.

## Step 3 — Configure and set `-v8-peva` [container, in /work/linux]
```bash
export ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
make bcm2711_defconfig
grep '^CONFIG_LOCALVERSION=' .config                  # expect "-v8"
make menuconfig                                       # look, search with /, exit without saving
./scripts/config --set-str CONFIG_LOCALVERSION "-v8-peva"
make olddefconfig
grep -E '^CONFIG_(LOCALVERSION|BLK_DEV_INITRD|DEVTMPFS)=' .config
make -s kernelrelease                                 # must end in -v8-peva
make savedefconfig
cp defconfig /work/yocto-introduction-course/03-kernel/bcm2711_peva_defconfig
```
If `BLK_DEV_INITRD` is not `=y`, enable it in menuconfig (General setup -> Initial RAM filesystem), then run `make olddefconfig` again.

## Step 4 — Build [container, in /work/linux]
```bash
time make -j$(nproc) Image modules dtbs 2>&1 | tee /work/l3-build.log
file arch/arm64/boot/Image                            # must say ARM64 boot executable
ls -l arch/arm64/boot/Image arch/arm64/boot/dts/broadcom/bcm2711-rpi-4-b.dtb
sha256sum arch/arm64/boot/Image | tee /work/yocto-introduction-course/03-kernel/Image.sha256
cp /work/l3-build.log /work/yocto-introduction-course/03-kernel/
make modules_install INSTALL_MOD_PATH=/work/rpi4-modules INSTALL_MOD_STRIP=1
ls /work/rpi4-modules/lib/modules/*/modules.dep       # if missing: sudo apt-get install -y kmod, then re-run modules_install
```

## Step 5 — Busybox initramfs [container]
```bash
cd /work
curl -LO https://busybox.net/downloads/busybox-1.37.0.tar.bz2
tar xf busybox-1.37.0.tar.bz2 && cd busybox-1.37.0
make defconfig
sed -i 's/^# CONFIG_STATIC is not set/CONFIG_STATIC=y/' .config
yes "" | make oldconfig >/dev/null
make -j$(nproc) CROSS_COMPILE=aarch64-linux-gnu-
file busybox                                          # must say aarch64 ... statically linked
make CROSS_COMPILE=aarch64-linux-gnu- CONFIG_PREFIX=/work/initramfs install
cd /work/initramfs
mkdir -p proc sys dev
sudo mknod -m 600 dev/console c 5 1
sudo mknod -m 666 dev/null c 1 3
cat > init <<'EOF'
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev
echo "== peva initramfs =="
uname -a; cat /proc/version; cat /proc/cmdline
exec /bin/sh
EOF
chmod +x init
find . | cpio -o -H newc -R 0:0 | gzip > /work/initramfs.cpio.gz
```
If busybox fails to compile in `tc.c`: set `CONFIG_TC` to off in `.config` and run `make` again. If `cpio` is missing: `sudo apt-get install -y cpio`.

## Step 6 — Copy to the SD card [host]
```bash
lsblk -o NAME,SIZE,RM,MODEL,MOUNTPOINT                # find the card: RM=1, ~59.5G
udisksctl mount -b /dev/sdX1                          # replace sdX1
D=/run/media/$USER/<label>                            # path printed by the mount command
cp ~/yocto-course/work/linux/arch/arm64/boot/Image $D/Image
cp ~/yocto-course/work/linux/arch/arm64/boot/dts/broadcom/bcm2711-rpi-4-b.dtb $D/k-bcm2711-rpi-4-b.dtb
cp ~/yocto-course/work/initramfs.cpio.gz $D/
sync
udisksctl unmount -b /dev/sdX1
```
Do not overwrite the existing `bcm2711-rpi-4-b.dtb` on the card.

## Step 7 — Gate 2: boot and capture [host]
1. `cd ~/yocto-course && ./run.sh picocom -b 115200 -g /work/yocto-introduction-course/03-kernel/serial-boot.log /dev/ttyACM0`
2. Insert the card, power on the Pi, press a key to stop autoboot.
3. At `U-Boot>` (use the addresses from Step 1; the card is `mmc 1`):
   ```
   setenv bootargs "console=ttyAMA0,115200 rdinit=/init"
   load mmc 1:1 ${kernel_addr_r} Image
   load mmc 1:1 ${ramdisk_addr_r} initramfs.cpio.gz
   setenv rdsize ${filesize}
   load mmc 1:1 ${fdt_addr_r} k-bcm2711-rpi-4-b.dtb
   fdt addr ${fdt_addr_r}
   fdt resize 8192
   load mmc 1:1 ${pxefile_addr_r} overlays/disable-bt.dtbo
   fdt apply ${pxefile_addr_r}
   booti ${kernel_addr_r} ${ramdisk_addr_r}:${rdsize} ${fdt_addr_r}
   ```
   Pass: the `== peva initramfs ==` banner and a `#` prompt.
4. If it stops at `Starting kernel ...`:
   - Try `console=ttyS0,115200` in `bootargs`.
   - Or boot with the firmware's device tree: `booti ${kernel_addr_r} ${ramdisk_addr_r}:${rdsize} ${fdt_addr}`.
   - If there is still no shell, stop.
5. At `#` run: `uname -a; cat /proc/version; cat /proc/cmdline; dmesg | head`. Exit picocom with `C-a C-x`.

## Step 8 — Deliver [host]
1. Copy the `uname -a`, `/proc/version` and `/proc/cmdline` output from `03-kernel/serial-boot.log` into `03-kernel/board-output.txt`.
2. Write `03-kernel/notes.md`: tree and commit, what you changed (`-v8-peva`, initramfs), what broke and how you fixed it, answers to the checkpoint questions. Say that modules are only staged, because the Pi runs from the initramfs. Open it in Zed.
3. Commit, tag and push:
   ```bash
   cd ~/yocto-course/work/yocto-introduction-course
   git add 03-kernel plan.md
   git commit -m "Add lecture 03 kernel homework"
   git tag -a hw03-kernel -m "Lecture 03: kernel homework"
   git push origin hw03 hw03-kernel
   ```
   The tag name `hw03-kernel` is the README's example; `task.md` does not name one.

## Short answers for notes.md
- Which tree: the vendor `raspberrypi/linux` tree, which has Pi 4 drivers and device trees not yet in mainline.
- Baseline config: `arch/arm64/configs/bcm2711_defconfig`; `make bcm2711_defconfig` expands it into a full `.config`.
- Verify config before compiling: `make -s kernelrelease` and `grep` the symbols in `.config`.
- Make variables: `ARCH=arm64` and `CROSS_COMPILE=aarch64-linux-gnu-`.
- Three outputs: `Image` in `arch/arm64/boot/`, `*.ko` modules across the tree, `*.dtb` in `arch/arm64/boot/dts/broadcom/`.
- Check arm64 without booting: `file arch/arm64/boot/Image`.
- Boot partition must be FAT because the Pi firmware and U-Boot read FAT; modules go to the root filesystem via `make modules_install INSTALL_MOD_PATH=<dir>`.
