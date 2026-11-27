SPDX-License-Identifier: GPL-2.0-only
SPDX-FileCopyrightText: 2026 Allan & Contributors
SPDX-FileCopyrightText: 2026 Paweł Phan <szop.hektar_1w@icloud.com>

Ubiquiti Wave Fiber ONU (UF-Wave-ONU)
*************************************

Intro
=====

The Ubiquiti Wave Fiber ONU (model UF-Wave-ONU) is a standalone desktop GPON
optical network unit (ONU) featuring a 2.5GbE RJ-45 Ethernet port and an SC/APC
optical GPON interface.

Hardware Specifications
-----------------------

* **SoC:** Realtek RTL9601D (one Lexra LX5281 MIPS I core, big-endian)
* **RAM:** 32 MiB DDR SDRAM
* **Storage:** 16 MiB SPI NOR Flash
* **Ethernet LAN:** Realtek RTL8221B 2.5GbE PHY connected via HSGMII/2500BASE-X
  interface (supporting 2500M, 1000M, and 100M full duplex)
* **Optical PON:** Realtek Europa RTL8290C integrated BOSA optical transceiver
  with Semtech GN25L95 2.5G laser driver (ITU-T G.984 GPON, 1310nm Tx / 1490nm Rx)
* **User Controls:** Hardware push button for reboot (<4 seconds) and factory
  configuration reset (≥4 seconds)
* **Indicators:** Multi-LED front panel for Power/System, GPON optical sync,
  and LAN link/activity, driven by the ``ubnt-ledmon`` hardware daemon
* **Power:** 24V passive PoE or 24V DC barrel input
* **Console:** Internal 3.3V TTL UART header (115200 8N1)

Flash Partition Layout (16 MiB SPI NOR)
---------------------------------------

The flash partition layout maintains a dual-bank architecture for failsafe A/B
firmware updates. Partitions ``boot``, ``hw``, and ``sec`` remain permanently
read-only to protect the factory bootloader and RF/optical calibration:

====== ============= ========= ==============================================
MTD    Name          Size      Description
====== ============= ========= ==============================================
mtd0   boot          256 KiB   Stock Ubiquiti U-Boot bootloader (Read-Only)
mtd1   env           64 KiB    Primary U-Boot environment
mtd2   env2          64 KiB    Redundant U-Boot environment
mtd3   config        384 KiB   Persistent configuration filesystem (JFFS2)
mtd4   k0            2048 KiB  Bank 0 Kernel (uImage, LZMA)
mtd5   r0            5312 KiB  Bank 0 Root filesystem (SquashFS)
mtd6   k1            2048 KiB  Bank 1 Kernel (uImage, LZMA)
mtd7   r1            5312 KiB  Bank 1 Root filesystem (SquashFS)
mtd8   rootfs_data   640 KiB   Overlay / JFFS2 storage
mtd9   data          64 KiB    Persistent data partition
mtd10  panic         64 KiB    Kernel crash / oops logger
mtd11  hw            64 KiB    Factory MAC & optical calibration (Read-Only)
mtd12  sec           64 KiB    Factory security tokens & keys (Read-Only)
====== ============= ========= ==============================================

How to Build
============

Build the complete firmware images using Buildroot from the repository root:

.. code-block:: bash

   make

The build artifacts are output to ``build/image/images/``:

* ``k0.uImage``: LZMA-compressed MIPS Linux 6.18 kernel
* ``r0.squashfs``: Minimal hardened SquashFS root filesystem
* ``update.bin``: Dual-component firmware update image
* ``update-signed.bin``: Monocypher digitally signed update package
* ``SHA256SUMS``: Cryptographic checksums of all output artifacts

Firmware Updates
================

Live Dual-Bank Updates
----------------------

From the running ONU command line:

.. code-block:: bash

   onu-update write /tmp/update-signed.bin

The updater checks digital signature validity, identifies the alternate bank,
writes the kernel and rootfs, verifies SHA-256 checksums, and arms the next boot
using dual-bank failover.

Web UI Updates
--------------

Signed firmware binaries (``update-signed.bin``) can be uploaded directly
through the Web Management interface under **System → Device → Maintenance**.

Attribution & Upstream
======================

This hardware port is based on the BuchOS platform by Paweł Phan
(`open-dfp-34x-2c <https://github.com/saquili/open-dfp-34x-2c>`_).
All novel drivers, DTS definitions, hardware daemons, and board adaptations
are released under the GNU General Public License v2.0 only (GPL-2.0-only).
