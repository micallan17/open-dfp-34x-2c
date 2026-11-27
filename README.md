# Open-Wave-Fiber (BuchOS for Ubiquiti Wave Fiber ONU)

[![License: GPL-2.0-only](https://img.shields.io/badge/License-GPL--2.0--only-blue.svg)](LICENSES/preferred/GPL-2.0-only.txt)
[![Target: Ubiquiti Wave Fiber ONU](https://img.shields.io/badge/Hardware-Ubiquiti%20Wave%20Fiber%20ONU-green.svg)](#hardware-specifications)
[![SoC: Realtek RTL9601D](https://img.shields.io/badge/SoC-Realtek%20RTL9601D-orange.svg)](#hardware-specifications)
[![LAN: 2.5GbE RTL8221B](https://img.shields.io/badge/LAN-2.5GbE%20RTL8221B-purple.svg)](#hardware-specifications)
[![Kernel: Linux 6.18 LTS](https://img.shields.io/badge/Kernel-Linux%206.18%20LTS-brightgreen.svg)](#features)

Open-source, fully rebuildable Linux firmware and modern web management panel for the **Ubiquiti Wave Fiber ONU** (`UF-Wave-ONU`).

---

## Origin & Credits

This project is a dedicated hardware port of **[open-dfp-34x-2c (BuchOS)](https://github.com/saquili/open-dfp-34x-2c)**, originally conceived, architected, and authored by **Paweł Phan** (`szop.hektar_1w@icloud.com`).

* Upstream `open-dfp-34x-2c` was designed exclusively for the **ODI DFP-34X-2C2 / DFP-34X-2C3 GPON SFP stick** (a pluggable SFP module interfacing over SerDes).
* **Open-Wave-Fiber** extends that foundation to support the standalone **Ubiquiti Wave Fiber ONU desktop chassis**, adding native support for the external **Realtek RTL8221B 2.5GbE PHY**, optical chassis status LEDs, physical reset button daemon, customized flash partitioning, browser time synchronization, and integrated Web UI factory reset functionality.
* We express deep appreciation to **Paweł Phan** for the exceptional software architecture, clean C daemons (`omcid`, `pond`, `timed`, `onu-act`), and modern web management frontend.

---

## Hardware Specifications

| Component | Specification | Details |
| :--- | :--- | :--- |
| **SoC** | Realtek RTL9601D | MIPS32r2 (Lexra LX5281 @ 600 MHz), Otto switch core |
| **System Memory** | 64 MiB DDR2 DRAM | Built-in |
| **Storage / Flash** | 16 MiB SPI NOR Flash | Macronix MX25L128 (4 KiB erase sectors) |
| **LAN PHY** | Realtek RTL8221B-VB-CG | **2.5 Gbps** / 1 Gbps / 100 Mbps RJ45 Ethernet (MDIO addr 5) |
| **Optical Transceiver (BOSA)** | Realtek Europa RTL8290C | Class B+ GPON BOSA + Semtech GN25L95 laser driver with automatic ER loop |
| **Front Status LEDs** | 5 multi-color LEDs | Power, LAN 2.5G/1G, and 3x Optical Signal Level indicators (White / Red) |
| **Reset Button** | Push Button (Active-LOW) | Connected to GPIO 19 (`sysfs 531`) |
| **Console Port** | 3.3V TTL Serial UART | 115200 baud 8N1 (`ttyS0`, divisor 109 from 200 MHz bus) |

---

## Features & Enhancements

* **Modern Linux Kernel:** Runs mainline Linux **6.18 LTS** for Realtek Otto architecture with hardware PTP packet timestamping.
* **Full 2.5GbE LAN Support:** Dedicated driver for the RTL8221B PHY with auto-negotiation, hardware flow control, and link status reporting.
* **Optical Signal Level Monitoring (`ubnt-ledmon`):**
  * Reads real-time optical receive power (dBm) from the hardware DDM registers.
  * Dynamically controls the 3 signal LEDs based on measured signal strength:
    * **3 White LEDs:** Signal ≥ -19 dBm (Excellent)
    * **2 White LEDs:** -19 dBm > Signal ≥ -24 dBm (Good)
    * **1 White LED:** -24 dBm > Signal ≥ -28 dBm (Fair)
    * **Red Blinking / Solid:** Loss of Signal (LOS) or signal out of specification (< -28 dBm or > -8 dBm).
* **Hardware Reset Button Monitor (`ubnt-btnmon`):**
  * **Short Press (0.4s – 4.0s):** Performs a graceful reboot.
  * **Long Press (≥ 4.0s):** Front LEDs strobe to indicate arming; releasing triggers a complete factory default reset.
* **Web UI Factory Reset:** One-click *"Restore factory settings"* button with root password confirmation in **System → Device**.
* **Browser Time Sync:** Built-in session persistence (`auth_shift_sessions`) so clicking *"Sync with browser"* never logs you out.
* **Safe Default Authentication:** Automatically ignores old Ubiquiti factory crypt hashes, cleanly defaulting to `root` / `admin`, and permits SSH password logins out of the box.
* **Failsafe Dual-Bank Updates:** Uses `onu-update` with Monocypher Ed25519 digital signatures. Factory calibration partitions (`hw`, `sec`, and `boot`) are permanently write-protected.

---

## Quick Start

### 1. Default Access
Connect your PC to the 2.5GbE Ethernet port of the Wave Fiber ONU and set your network adapter to:
* **IP Address:** `192.168.1.100`
* **Subnet Mask:** `255.255.255.0`
* **Gateway:** `192.168.1.1`

### 2. Web Management Panel
Open your browser and navigate to:
```text
https://192.168.1.1/
```
* **Username:** `root` (or `admin`)
* **Default Password:** `admin`

*(Upon first sign-in, the panel will prompt you to set your new personal password).*

### 3. SSH Access
```bash
ssh root@192.168.1.1
```
* **Password:** `admin` (or your configured root password)

---

## Flash Layout & Safety

The 16 MiB SPI NOR flash is divided into protected dual system banks and persistent storage:

```
0x000000 ┌──────────────────────────────────────┐ 256 KiB   (mtd0: boot - READ-ONLY)
         │ U-Boot Bootloader                    │
0x040000 ├──────────────────────────────────────┤ 8 KiB     (mtd1: env)
         │ U-Boot Environment                   │
0x042000 ├──────────────────────────────────────┤ 8 KiB     (mtd2: env2)
         │ U-Boot Secondary Environment         │
0x044000 ├──────────────────────────────────────┤ 240 KiB   (mtd3: config - JFFS2)
         │ Persistent Settings & Secrets        │
0x080000 ├──────────────────────────────────────┤ 2 MiB     (mtd4: k0 - Bank 0 Kernel)
         │ Bank 0 Kernel (uImage)               │
0x280000 ├──────────────────────────────────────┤ 5312 KiB  (mtd5: r0 - Bank 0 Rootfs)
         │ Bank 0 Rootfs (SquashFS)             │
0x7B0000 ├──────────────────────────────────────┤ 448 KiB   (mtd8: oops)
         │ Kernel Crash Dumps (mtdoops)         │
0x820000 ├──────────────────────────────────────┤ 64 KiB    (mtd9: rr)
0x830000 ├──────────────────────────────────────┤ 2 MiB     (mtd6: k1 - Bank 1 Kernel)
         │ Bank 1 Kernel (uImage)               │
0xA30000 ├──────────────────────────────────────┤ 5312 KiB  (mtd7: r1 - Bank 1 Rootfs)
         │ Bank 1 Rootfs (SquashFS)             │
0xF60000 ├──────────────────────────────────────┤ 512 KiB   (mtd10: data)
0xFE0000 ├──────────────────────────────────────┤ 64 KiB    (mtd11: hw - READ-ONLY)
         │ Factory MAC, Calibration, & Board ID │
0xFF0000 ├──────────────────────────────────────┤ 64 KiB    (mtd12: sec - READ-ONLY)
         │ Factory Optical Calibration Data     │
0x1000000 └──────────────────────────────────────┘
```

> [!IMPORTANT]
> Partitions `mtd0` (`boot`), `mtd11` (`hw`), and `mtd12` (`sec`) are permanently marked **read-only** in the kernel device tree. They are never modified or overwritten during firmware updates, guaranteeing recovery.

---

## Upgrades & Updates

### Web UI
1. Navigate to **System → Software**.
2. Select the signed firmware update file (`update-signed.bin`).
3. Click **Upgrade**. The system verifies the digital signature, writes to the standby bank, and reboots cleanly.

### Command Line (`onu-update`)
From an SSH root prompt:
```bash
# Upload update-signed.bin to /tmp
mount -o remount,size=16M /tmp

# Write and verify update on standby bank
onu-update write /tmp/update-signed.bin

# Check bank status
onu-update status

# Try the new bank on next boot
onu-update try

reboot
```

---

## Building from Source

### Prerequisites
* A Linux host (Debian 12, Ubuntu 22.04/24.04, or WSL2).
* Dependencies:
  ```bash
  sudo apt update
  sudo apt install -y build-essential libncurses-dev bison flex libssl-dev \
      libelf-dev u-boot-tools rsync git python3 python3-pip
  ```

### Build Steps
```bash
# Clone the repository
git clone -b wave-fiber-onu https://github.com/micallan17/open-dfp-34x-2c.git
cd open-dfp-34x-2c

# Build the complete image (kernel, rootfs, and update package)
make image

# Sign the resulting update package with your release key
python3 br2-external/board/dfp-34x-2c3/signupdate.py sign \
    ~/.keys/wavefiber-release-key.pem \
    build/image/images/update.bin \
    build/image/images/update-signed.bin
```

---

## License

This software is released under the **GNU General Public License v2.0 only** (`GPL-2.0-only`), preserving all original upstream copyrights and licenses:

* **Open-Wave-Fiber Port:** Copyright (C) 2026 Allan & Contributors.
* **open-dfp-34x-2c / BuchOS Base:** Copyright (C) 2026 Paweł Phan (`szop.hektar_1w@icloud.com`).
* **Linux Kernel:** Copyright (C) Linus Torvalds and Linux kernel contributors.
* **Monocypher:** Dual-licensed under BSD-2-Clause / CC0.

For full license texts, see the [`LICENSES/`](LICENSES/) directory.

*Disclaimer: Ubiquiti, EdgePoint, UFiber, and Wave are trademarks or registered trademarks of Ubiquiti Inc. This open-source project is independent and has no official affiliation, sponsorship, or endorsement from Ubiquiti Inc.*
