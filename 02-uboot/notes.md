# 💻 Homework — Rpi: U-Boot Build from Source

## Setup

Setup A)

```
┌─ MacBook (macOS)────────────────────────┐
│  VS Code window (just the screen and    │
│  keyboard; nothing runs here)           │
└──────────────┬──────────────────────────┘
               │  SSH over Wi-Fi
┌─ UM790 Pro (Ubuntu 26.04) ──────────────┐
│  The real machine. Your files live here.│
│  prompt: <user>@<host>                  │
│                                         │
│   ┌─ Container (Ubuntu 24.04) ───────┐  │
│   │  A disposable "mini computer"    │  │
│   │  with build tools installed.     │  │
│   │  prompt: <user>@yocto-build      │  │
│   └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

Setup B)

```
┌─ UM790 Pro (Ubuntu 26.04) ──────────────┐
│  The real machine. Your files live here.│
│  prompt: <user>@<host>                  │
│                                         │
│   ┌─ Container (Ubuntu 24.04) ───────┐  │
│   │  A disposable "mini computer"    │  │
│   │  with build tools installed.     │  │
│   │  prompt: <user>@yocto-build      │  │
│   └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

Remote SSH means VS Code on the Mac shows and edits files that live on <host>. Its terminal is a <host> terminal. MacBook is the screen and keyboard. The container is an isolated Ubuntu 24.04 running inside <host>:
- Container is disposable. When it exits, everything inside it is thrown away, except /work.
- The /work is a shared folder.

## 🛠️ Part 1 — Build the Binaries

Upstream U-Boot lives at <https://source.denx.de/u-boot/u-boot.git>.

**Task 1.1 — Clone the source.**
Clone the repo. You have a choice to make: the full history, or just enough to
build one version.
- *Question:* what is the trade-off between a full clone and a shallow,
  single-branch clone? When would each matter?
    - *Answer*: a full clone downloads every commit, branch and tag in the repository's history, so it's much larger and slower to fetch. A shallow, single-branch clone (`--depth=1 --branch <tag>`) downloads only the commit at that tag, plus the files it needs. That's much smaller and faster, but the repo has no history: `git log`, `git blame` and `git bisect` won't go past that commit, and you can't switch to other versions without fetching more. A shallow clone suits a one-off build of a known release, or a CI job or a slow connection. A full clone suits developing or patching U-Boot, bisecting a regression, or comparing several releases.
- *Hint:* look at `--depth` and `--branch`. Build a known release
  (e.g. `v2024.10`), not random `master`.
    - *Clone*: git clone --depth=1 --branch v2026.07 https://git.u-boot-project.org/u-boot/u-boot.git

**Task 1.2 — Identify your board.**
Read `doc/board/broadcom/raspberrypi.rst` in the source tree.
- Write down your board's **architecture** (32-bit vs 64-bit).
    - the Pi 4's chip (BCM2711) has Cortex-A72 cores, which implement ARMv8-A and can run 64-bit
    - 32-bit is a compatibility option (rpi_4_32b_defconfig)
- Write down the **`defconfig` name** for your model.
    - `rpi_arm64_defconfig` (the 64-bit Pi 4B option I used; the doc also lists `rpi_4_defconfig`, see Task 1.4)
    - Raspberry Pi 4B

**Task 1.3 — Install the toolchain.**
Read `doc/build/gcc.rst` and follow the instructions for *your* Linux
distribution and the cross-compiler for *your* architecture.
- *Decision:* a 32-bit Rpi needs the ARM32 cross toolchain; a 64-bit Rpi needs
  the ARM64 one. Which does your board need (from Task 1.2)?
    - ARM64
    - *Done*: the toolchain lives in the `yocto-build:24.04` container image (built from `docker/Dockerfile`, which installs `gcc-aarch64-linux-gnu`). Started with `./run.sh`; checked with `aarch64-linux-gnu-gcc --version` → 13.3.0.

**Task 1.4 — Configure the build.**
- Ran inside the container (`/work` is `~/yocto-course/work`):
  ```bash
  cd /work/u-boot
  make O=build rpi_arm64_defconfig
  ```
- *Note*: the doc lists both `rpi_4_defconfig` and `rpi_arm64_defconfig` as 64-bit Pi 4B options. I used `rpi_arm64_defconfig` (the answer key's choice). It takes its device tree from the firmware, not the embedded one, so the `.dtb` copied to the SD card may not be the one U-Boot uses.

**Task 1.5 — Point the build at your cross-compiler.**
  ```bash
  export CROSS_COMPILE=aarch64-linux-gnu-
  export ARCH=arm64
  ```

**Task 1.6 — Build, then collect the outputs.**
- Ran `make O=build -j$(nproc)` (16 cores), output logged to `work/u-boot-build.log`. Exit status 0.
- Collected into `work/rpi4-boot/`:
  - `build/u-boot.bin` (939472 bytes)
  - `build/arch/arm/dts/bcm2711-rpi-4-b.dtb` (40888 bytes)
- *Version*: the source tree is `v2026.07`, not `v2024.10` from the answer key, so the banner will say 2026.07. I haven't confirmed the banner from the binary yet.
- *Question (DTB naming):* the pattern is `<soc>-rpi-<model>-<revision>.dtb`. The SoC prefix changes with the chip (`bcm2711` for Pi 4, `bcm2836` for Pi 2), `rpi` marks the Raspberry Pi boards, `<model>` is the model number, and `<revision>` is the board revision letter (`b`). For a Raspberry Pi 2 Model B the file is `bcm2836-rpi-2-b.dtb`.

## 💾 Part 2 — Prepare Binaries and Flash the SD Card

**Task 2.1 — Fetch the firmware blobs.**
  ```bash
  mkdir -p /home/<user>/yocto-course/work/rpi-firmware
  cd /home/<user>/yocto-course/work/rpi-firmware
  git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git .
  ```
- Clone is about 413 MB. It's kept outside the course repo.

**Task 2.2 — Copy the right blobs.**
- Copied into `work/rpi4-boot/`:
  - `boot/start4.elf` and `boot/fixup4.dat` (Pi 4; `start.elf`/`fixup.dat` are for Pi 1/2/3)
  - `boot/overlays/disable-bt.dtbo` → `overlays/`
- Skipped `boot/bootcode.bin`: the Pi 4 loads its first-stage bootloader from the EEPROM, so it's not needed on the card.
- *Question (why `start*.elf` differs):* the GPU firmware is built for each SoC's VideoCore hardware. The Pi 4 (BCM2711) uses a different GPU from the Pi 1/2/3, so its firmware has a different file name (`start4.elf`/`fixup4.dat`). The `fixup` file matches its `start` file and patches it for the board's memory layout.

**Task 2.3 — Write a minimal `config.txt`.**
- Wrote `work/rpi4-boot/config.txt`:
  ```ini
  enable_uart=1
  kernel=u-boot.bin
  arm_64bit=1
  dtoverlay=disable-bt
  ```
- `arm_64bit=1` is kept because the build is `arm64`.

**Task 2.4 — Find and format the SD card.**
- Card: microSDXC via USB reader. Found with `lsblk -o NAME,SIZE,RM,MODEL,MOUNTPOINT`: `sda`, 59.5G, removable (`RM=1`). Checked `/sys/block/sda/removable` = 1 before writing. The internal disk is `nvme0n1`; I didn't touch it.
- Unmounted the auto-mounted partition: `udisksctl unmount -b /dev/sda1`.
- Ran, with sudo:
  ```bash
  sudo parted /dev/sda --script mklabel msdos mkpart primary fat32 1MiB 100%
  sudo mkfs.vfat -F 32 /dev/sda1
  ```
- Verified: `lsblk -o NAME,PTTYPE,FSTYPE,UUID /dev/sda` → `dos` table, `sda1` is `vfat`, UUID `2CB5-BB66`; `FSVER` is FAT32.

**Task 2.5 — Copy the boot files and flash.**
- Mounted with `udisksctl mount -b /dev/sda1` (→ `/run/media/<user>/2CB5-BB66`), no sudo needed.
- Copied from `work/rpi4-boot/`:
  - to the root: `start4.elf`, `fixup4.dat`, `bcm2711-rpi-4-b.dtb`, `u-boot.bin`, `config.txt`
  - to `overlays/`: `disable-bt.dtbo`
- `sync`, then checked the copies with `sha256sum` against the source files. All five match. `disable-bt.dtbo` was checked by size (1073 bytes).
- Unmounted with `udisksctl unmount -b /dev/sda1`. The card is now clean to remove.

**Task 2.6 — Boot the board.** *(done)*
- Wiring: Debug Probe UART lead to the Pi 4 header: black GND → pin 6, probe RX (yellow) → pin 8 (TXD), probe TX (red) → pin 10 (RXD). The probe's UART is `/dev/ttyACM0`.
- `run.sh` only passed `/dev/ttyUSB0` into the container, so I added `[ -e /dev/ttyACM0 ] && args+=(--device /dev/ttyACM0)` to `/home/<user>/yocto-course/run.sh`.
- Capture: `./run.sh picocom -b 115200 /dev/ttyACM0`, started before powering on the Pi.
- First try failed with `FATAL: read zero bytes from port`: the probe re-enumerated (USB device 006 → 007) during the session. The second try worked.
- Result: `U-Boot 2026.07`, `RPI 4 Model B`, and a `U-Boot>` prompt.
- Compared with the answer key:
  - The `Card did not respond to voltage select!` and `Boot failed (err=-14)` lines, and the Ethernet `PHY ... TIMEOUT` lines, also appear in the key's log. They are expected with no EFI system partition and no network cable.
  - DRAM is 1.9 GiB here, not 3.9 GiB. The board is a smaller-RAM Pi 4B than the key's.
  - The version is 2026.07, not 2024.10, because the tree is v2026.07.
- Captured logs:
```
~/yocto-course  ./run.sh picocom -b 115200 /dev/ttyACM0
picocom v3.1

port is        : /dev/ttyACM0
flowcontrol    : none
baudrate is    : 115200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
hangup is      : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        : 
omap is        : 
emap is        : crcrlf,delbs,
logfile is     : none
initstring     : none
exit_after is  : not set
exit is        : no

Type [C-a] [C-h] to see available commands
Terminal ready


U-Boot 2026.07 (Dec 15 2026 - 13:51:45 +0000)

DRAM:  1.9 GiB
RPI 4 Model B (0xb03115)
Core:  178 devices, 18 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... Card did not respond to voltage select! : -110
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
USB DWC2
USB XHCI 1.00
Bus usb@7e980000: 1 USB Device(s) found
Bus xhci_pci: 2 USB Device(s) found
      scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
Card did not respond to voltage select! : -110
Cannot persist EFI variables without system partition
** Booting bootflow '<NULL>' with efi_mgr
Loading Boot0000 'mmc 1' failed
EFI boot manager: Cannot load any image
Boot failed (err=-14)
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
Could not start ethernet@7d580000
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
Could not start ethernet@7d580000
U-Boot> 
```

```
U-Boot> reset
resetting ...
U-

U-Boot 2026.07 (Dec 15 2026 - 13:51:45 +0000)

DRAM:  1.9 GiB
RPI 4 Model B (0xb03115)
Core:  178 devices, 18 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... Card did not respond to voltage select! : -110
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
USB DWC2
USB XHCI 1.00
Bus usb@7e980000: 1 USB Device(s) found
Bus xhci_pci: 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
U-Boot> 
```

## Appendix — `run.sh`

The helper script that starts the build container. It's outside the course repo (in the top-level `yocto-course` folder), and the `ttyACM0` line was added for Task 2.6. The `ttyUSB0` line is unchanged from the original.

```bash
#!/bin/bash
# Start an interactive shell in the build container.
#   ~/yocto-course/work  (host)  <->  /work  (container)
# The container is thrown away on exit (--rm); only /work persists.
# If a USB serial adapter is plugged in (/dev/ttyUSB0, etc.), pass it through too.
args=(--rm -it --hostname yocto-build -v "$HOME/yocto-course/work:/work")
[ -e /dev/ttyUSB0 ] && args+=(--device /dev/ttyUSB0)
[ -e /dev/ttyACM0 ] && args+=(--device /dev/ttyACM0)
exec docker run "${args[@]}" yocto-build:24.04 "$@"
```
