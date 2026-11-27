<!-- SPDX-License-Identifier: GPL-2.0-only -->
<!-- SPDX-FileCopyrightText: 2026 Allan & Contributors -->
<!-- SPDX-FileCopyrightText: 2026 Paweł Phan <szop.hektar_1w@icloud.com> -->

# Contributing to Open-Wave-Fiber

Thank you for your interest in improving **Open-Wave-Fiber** (`open-wave-fiber-onu-fw`)!

This project is an open-source hardware port of **[open-dfp-34x-2c](https://github.com/saquili/open-dfp-34x-2c)**, bringing BuchOS to the **Ubiquiti Wave Fiber ONU** desktop unit.

---

## Developer Certificate of Origin (DCO)

Every commit must carry a `Signed-off-by:` line with your real name and reachable email address:

```text
Signed-off-by: Your Name <your.email@example.com>
```

This certifies that you wrote the change or otherwise have the right to submit it under the project's license, in terms of the [Developer Certificate of Origin 1.1](https://developercertificate.org/).

You can add this automatically by using:
```bash
git commit -s
```

---

## Licensing Requirements

All code authored in this project is strictly licensed under the **GNU General Public License v2.0 only (`GPL-2.0-only`)**.

When adding or modifying files:
1. Always include the standard SPDX header and copyright at the top of the file:
   ```c
   /* SPDX-License-Identifier: GPL-2.0-only */
   /* SPDX-FileCopyrightText: 2026 Your Name <your.email@example.com> */
   ```
2. Never remove existing copyright notices or author credits from upstream files.
3. If porting code from another permissive project (e.g., BSD-2-Clause or MIT), retain the original license headers and ensure compatibility.

---

## Submitting Pull Requests

1. **Branching:** Work in a feature or fix branch branching from `main`.
2. **Flash Budget:** Keep partition sizes within the Wave Fiber ONU flash budget:
   * Kernel partition budget: 2048 KiB (`mtd4` / `mtd6`)
   * Rootfs partition budget: 5312 KiB (`mtd5` / `mtd7`)
   * Check your build with:
     ```bash
     tools/image-budget/image-budget --images build/image/images --enforce k0 r0
     ```
3. **Partition Protection:** Under no circumstances should patches write to or resize partitions `boot` (`mtd0`), `hw` (`mtd11`), or `sec` (`mtd12`). These hold factory calibration data and the primary bootloader.
4. **Testing:** Before submitting a PR, verify builds with `make image` and test on live Wave Fiber ONU hardware where possible.
