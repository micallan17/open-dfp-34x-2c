<!-- SPDX-License-Identifier: GPL-2.0-only -->
<!-- SPDX-FileCopyrightText: 2026 Allan & Contributors -->
<!-- SPDX-FileCopyrightText: 2026 Paweł Phan <szop.hektar_1w@icloud.com> -->

# Security Policy

The Ubiquiti Wave Fiber ONU (`open-wave-fiber-onu-fw`) sits between an operator's GPON optical line and a local network or router, providing an SSH server and a web management panel on the LAN side.

Please report any suspected vulnerabilities or weaknesses privately before disclosing them publicly.

## How to Report

* **Through GitHub (Recommended):** Use this repository's [**Security tab → Report a vulnerability**](https://github.com/micallan17/open-wave-fiber-onu-fw/security/advisories/new) to open a private advisory.
* **Upstream Issues:** If a finding is within the upstream core BuchOS daemons (`omcid`, `timed`, `onu-act`, upstream `pond`) and not specific to the Wave Fiber ONU port, it should also be reported to Paweł Phan (`szop.hektar_1w@icloud.com`) at [saquili/open-dfp-34x-2c](https://github.com/saquili/open-dfp-34x-2c/security).

When submitting a report, please include:
1. The affected component or service (kernel, `pond`, `ubnt-ledmon`, `ubnt-btnmon`, etc.).
2. The specific commit hash or firmware build version.
3. Steps to reproduce the issue and an assessment of its impact.
4. **Do not include** personal or operator credentials, private keys, MAC addresses, or line captures in public issues.

## Scope

### In Scope
* Code developed for this hardware port:
  * Linux 6.18 kernel on RTL9601D and Device Tree (`ubnt-wave-fiber-onu.dts`).
  * Realtek RTL8221B 2.5GbE PHY integration.
  * Realtek Europa RTL8290C BOSA & GN25L95 laser driver integration.
  * Hardware daemons: `ubnt-ledmon`, `ubnt-btnmon`, and `/usr/sbin/onu-factory-reset`.
  * Panel web interface, session management (`auth_shift_sessions`), and factory reset routines.
  * Firmware update packaging and Monocypher digital signing mechanisms.

### Out of Scope
* Physical attacks requiring direct board disassembly and SPI flash desoldering/clip programming.
* The stock Ubiquiti U-Boot bootloader (`mtd0: boot`), which remains unmodified.
* Upstream operator OLT infrastructure.
