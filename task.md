# 💻 Homework — Rpi: U-Boot Build from Source

**Goal:** build U-Boot from upstream source for your Raspberry Pi, prepare the
remaining boot binaries, flash a bootable SD card, and confirm U-Boot starts on
the board over the serial console.

This assignment is deliberately **not** a copy-paste script. Each task tells you
*what* to achieve and *where to look*; you work out the exact commands. When
you're stuck or want to check your work, the verified commands are in the
[Answer Key](#-answer-key) at the end — try to reach them yourself first.


## Learning objectives

By the end you should be able to:

- Clone and build U-Boot from upstream source with a cross-compiler.
- Read a board's U-Boot documentation to find its architecture and `defconfig`.
- Identify which boot artifacts come from U-Boot and which come from the
  Raspberry Pi firmware, and why both are needed.
- Partition, format, and flash a bootable SD card by hand.
- Bring up U-Boot on real hardware over a serial console.

**Target hardware:** Raspberry Pi 4 (adapt for your model where noted).


## 🛠️ Part 1 — Build the Binaries

Upstream U-Boot lives at <https://source.denx.de/u-boot/u-boot.git>.

**Task 1.1 — Clone the source.**
Clone the repo. You have a choice to make: the full history, or just enough to
build one version.
- *Question:* what is the trade-off between a full clone and a shallow,
  single-branch clone? When would each matter?
- *Hint:* look at `--depth` and `--branch`. Build a known release
  (e.g. `v2024.10`), not random `master`.

**Task 1.2 — Identify your board.**
Read `doc/board/broadcom/raspberrypi.rst` in the source tree.
- Write down your board's **architecture** (32-bit vs 64-bit).
- Write down the **`defconfig` name** for your model.

**Task 1.3 — Install the toolchain.**
Read `doc/build/gcc.rst` and follow the instructions for *your* Linux
distribution and the cross-compiler for *your* architecture.
- *Decision:* a 32-bit Rpi needs the ARM32 cross toolchain; a 64-bit Rpi needs
  the ARM64 one. Which does your board need (from Task 1.2)?

**Task 1.4 — Configure the build.**
Apply the `defconfig` you found. Build into a separate `build/` output dir so the
source tree stays clean.
- *Hint:* U-Boot's build uses `make O=<dir> <defconfig>`.

**Task 1.5 — Point the build at your cross-compiler.**
Before building, tell the build system which toolchain and architecture to use.
- *Hint:* two environment variables — one names the toolchain prefix, one names
  the architecture.

**Task 1.6 — Build, then collect the outputs.**
Build the binaries, then copy these two files into a **separate working folder**
(you'll need them when flashing):
- the U-Boot binary itself;
- the device tree blob (`.dtb`) for your board.
- *Question:* the DTB filename encodes your model. For Rpi 4 it's
  `bcm2711-rpi-4-b.dtb`. What is the pattern, and what would the file be called
  for a Raspberry Pi 2 Model B?


## 💾 Part 2 — Prepare Binaries and Flash the SD Card

To make the SD card bootable, some required files live **outside** U-Boot — they
come from the Raspberry Pi firmware. Understanding *why* is part of the exercise.

**Task 2.1 — Fetch the firmware blobs.**
Clone the Raspberry Pi firmware repo
(<https://github.com/raspberrypi/firmware.git>) — a shallow single-branch clone
is enough.

**Task 2.2 — Copy the right blobs.**
Into the same folder as your U-Boot binaries, copy the firmware files your model
needs. Figure out which ones apply to *your* board:
- the GPU bootloader stage (`bootcode.bin`) — needed by some models but not all;
- the GPU firmware and its fixup file (the `start*.elf` / `fixup*.dat` pair);
- the `disable-bt` overlay — you'll need it later so U-Boot and the kernel share
  one UART console.
- *Question:* which of these does the Rpi 4 need, and which does it skip? Why is
  the `start*.elf` filename different across models?

**Task 2.3 — Write a minimal `config.txt`.**
The Raspberry Pi firmware reads `config.txt` first and it's what tells the board
to load U-Boot as the "kernel". Create one in the same folder that:
- enables the UART;
- loads `u-boot.bin` as the kernel;
- selects 64-bit mode (for a 64-bit board);
- applies the `disable-bt` overlay.
- *Gotcha:* 32-bit is the default — on an ARM32 board you must **remove** the
  64-bit flag.

**Task 2.4 — Find and format the SD card.**
Plug in the SD card and identify its device node (`/dev/sdX`) — get this wrong
and you can wipe the wrong disk, so verify it.
- *Hint:* `sudo dmesg` shows the most recent `/dev/sdX` activity.
Then give it an MS-DOS label with a single FAT32 partition and format it. Make
sure it isn't mounted first.

**Task 2.5 — Copy the boot files and flash.**
Mount the FAT32 partition and copy everything from your working folder: the GPU
firmware, the DTB, `u-boot.bin`, `config.txt`, and the overlay (into an
`overlays/` subdir). `sync` and unmount cleanly.

**Task 2.6 — Boot the board.**
Insert the SD card into the Rpi, connect the serial converter, and power on.
Capture the serial output. Success looks roughly like the log in the Answer Key —
you should land at a `U-Boot>` prompt.


## Imporant notes 

1. Keep all the outputs you used on this stage, we will need them later on
2. Do not just repeat instructions, try to understand the what's and why's of what you are doing
3. Gather all doubts throughout your research, we will face them synchronously. This is the highest value of the course 


## ✅ Answer Key

> These are the verified commands for a **Raspberry Pi 4**. Adapt paths and
> filenames for other models. Try the tasks first — check here after.

<details>
<summary><strong>Part 1 — Build the Binaries</strong></summary>

Clone (full history):

```bash
git clone https://source.denx.de/u-boot/u-boot.git
```

Clone (shallow, one version — much faster):

```bash
git clone --depth=1 --branch v2024.10 https://source.denx.de/u-boot/u-boot.git
```

Configure (Rpi 4 `defconfig`, out-of-tree build):

```bash
make O=build rpi_arm64_defconfig
```

Export the cross-compiler environment:

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64
```

Build:

```bash
make -j$(nproc)
```

Collect the outputs (into a separate working folder):

- `build/u-boot.bin`
- `build/arch/arm/dts/bcm2711-rpi-4-b.dtb`

> DTB naming pattern: `*-rpi-<NUM>-<LETTER>.dtb`.
> Example: Rpi 2B → `*-2-b.dtb` → `bcm2836-rpi-2-b.dtb`.

</details>

<details>
<summary><strong>Part 2 — Prepare Binaries and Flash the SD Card</strong></summary>

Fetch the firmware blobs:

```bash
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```

Copy these into the same dir as the U-Boot binaries:

- `boot/bootcode.bin` — only Rpi 1/2/3, **not** Rpi 4
- `boot/start4.elf` — Rpi 4 (`start.elf` for Rpi 1/2/3)
- `boot/fixup4.dat` — Rpi 4 (`fixup.dat` for Rpi 1/2/3)
- `boot/overlays/disable-bt.dtbo`

`config.txt` (Rpi 4):

```ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

> Remove `arm_64bit=1` on ARM32 boards.

Find the SD card device:

```bash
sudo dmesg   # look for the last /dev/sdX activity
```

Format (make sure it isn't mounted):

```bash
sudo umount /dev/sdX1                # if mounted
sudo parted /dev/sdX --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sdX1
```

Mount and copy the boot files:

```bash
sudo mkdir -p /mnt/boot
sudo mount /dev/sdX1 /mnt/boot
sudo cp start4.elf fixup4.dat bcm2711-rpi-4-b.dtb u-boot.bin config.txt /mnt/boot/
sudo mkdir /mnt/boot/overlays
sudo cp disable-bt.dtbo /mnt/boot/overlays
sync
sudo umount /mnt/boot
```

</details>

<details>
<summary><strong>Expected serial output</strong></summary>

```text
U-Boot 2024.10 (Mar 27 2026 - 10:39:47 -0300)
DRAM:  948 MiB (effective 3.9 GiB)
RPI 4 Model B (0xc03115)
Core:  177 devices, 17 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... Card did not respond to voltage select! : -110
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000
PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
Bus xhci_pci: Register 5000420 NbrPorts 5
Starting the controller
USB XHCI 1.00
scanning bus xhci_pci for devices... 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0
Card did not respond to voltage select! : -110
No EFI system partition
No EFI system partition
Failed to persist EFI variables
No EFI system partition
Failed to persist EFI variables
No EFI system partition
Failed to persist EFI variables
** Booting bootflow '<NULL>' with efi_mgr
Loading Boot0000 'mmc 1' failed
EFI boot manager: Cannot load any image
Boot failed (err=-14)
Card did not respond to voltage select! : -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
U-Boot>
```

</details>
