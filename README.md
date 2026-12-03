# KernelSU-Next + TWRP for Lava Play Ultra 5G (lxx521 / MT6878)

KernelSU-Next root and a TWRP vendor_boot build pipeline for the Lava Play
Ultra 5G. Nothing here writes to `/system`; the root is delivered through a
patched `init_boot` ramdisk, and recovery through `vendor_boot`.

## Device

| Item | Value |
|---|---|
| Model | Lava Play Ultra 5G |
| Codename | lxx521 |
| SoC | MediaTek Dimensity 7300 (MT6878) |
| Android | 15 (SDK 35) |
| Kernel | 6.1.115-android14-11 |
| KMI | android14-6.1 |
| Partition scheme | Virtual A/B |
| Active slot | `_a` (confirmed on device) |

## Version policy

The workflows build from a **single KernelSU-Next release so the LKM, manager
APK and `ksud` always match**. Canonical version is **v3.4.2**.

The binaries attached to GitHub Release
[v1.0-ksu-lxx521](https://github.com/bigfguy8/TWRP-Lava-Play-Ultra-lxx521-KernelSU/releases/tag/v1.0-ksu-lxx521)
are the **pre-fix root setup for this device** (v3.4.2 labelling). Don't mix
old and newly generated files — flash an `init_boot` produced by the updated
workflow and install the matching **v3.4.2** manager APK from the same build.

**Manager package rename:** v3.4.2 ships as `com.rifsxd.ksunext`, not the old
`me.weishu.kernelsu`. Installing the new APK adds a second app; it does not
replace the old one. Once `com.rifsxd.ksunext` shows active root and populated
`/data/adb/modules`, the legacy `me.weishu.kernelsu` v3.3.1 app can be safely
uninstalled.

**Two different "stock" hashes:** the CI image downloaded from the Release is
`init_boot_stock.img` = `02a681928e86ff82b37b247715b45f81c5b1d4213bbb5d5bd071303cedab2d0e`,
while this device's actual stock `init_boot_a` is
`51ff3ad411414f4ecd503ae83064647df7ee3527d1cd30ec04ba1fa60756c989`. A CI-built
image uses the Release file as its base; for rollback always use the on-device
backup with the `51ff3ad4…` hash, never the Release "stock" image.

## Workflows

Both are manual (`workflow_dispatch`) only — no build runs on a push.

| Workflow | Output | Notes |
|---|---|---|
| `.github/workflows/build-lxx521.yml` | patched `init_boot` + assets, optional TWRP `vendor_boot` | downloads stock `init_boot` from the Release; patches it with official `ksud boot-patch` (ksuinit + LKM); ships `ksud` as an asset; clones/verifies the device tree |
| `.github/workflows/main.yml` | TWRP `vendor_boot` | same device-tree clone/verification, dispatch only |

`build-twrp.yml` was removed; the TWRP job now lives in the two workflows
above.

## Before you flash

1. **Back up the stock partitions.** The device's backup is in
   `/sdcard/lxx521_backup/` (keep a copy on your PC). For `init_boot_a` use
   **only** the verified stock image `init_boot_a_STOCK_51ff3ad4.img`
   (`51ff3ad4…`) — the older `init_boot_a_PATCHED_e5ccb369.img` is a patched
   image and is not stock. Also keep `boot_a.img`, `vbmeta_a.img` and
   `dtbo_a.img`.
2. **Verify the files you downloaded:**
   ```bash
   sha256sum -c SHA256SUMS
   ```
   All four lines must say `OK`. The hashes cover `init_boot_stock.img`,
   `init_boot-patched.img`, `kernelsu-lkm-android14-6.1.ko` and
   `kernelsu-manager.apk`.
3. Battery 70% or better, bootloader unlocked, and confirm the active slot:
   ```bash
   fastboot getvar current-slot
   ```
   It should report `a` on this device.

## Install (root)

```bash
fastboot flash init_boot_a init_boot-patched.img
fastboot --set-active=a
fastboot reboot
```

Then install the matching **v3.4.2** KernelSU-Next manager APK from the same
build. It installs as **`com.rifsxd.ksunext`** (the old `me.weishu.kernelsu`
app stays installed separately). **Open the new app once** — it contains
`lib/arm64-v8a/libksud.so` and extracts `/data/adb/ksud`. After reboot, check
that the module system is alive:

```bash
adb shell "ls -l /data/adb/ksud /data/adb/modules 2>/dev/null"
adb shell "dumpsys package com.rifsxd.ksunext | grep versionName"
```

Once `com.rifsxd.ksunext` shows active root and a populated
`/data/adb/modules`, the legacy `me.weishu.kernelsu` v3.3.1 app can be
uninstalled. If `ksud` is missing, install/open the v3.4.2 app once; if root is
missing entirely, reflash the `init_boot` produced by the workflow above.

## Recovery / rollback

To remove root, flash **your own stock backup for the active slot**:

```bash
fastboot flash init_boot_a /sdcard/lxx521_backup/init_boot_a_STOCK_51ff3ad4.img
fastboot --set-active=a
fastboot reboot
```

Never use the Release `init_boot_stock.img` (`02a6819…`) as this device's
rollback image, and never use the old patched `e5ccb369…` file.

Do not flash `init_boot_stock.img` from this repo to a slot unless its hash
matches your backup — slots can differ.

## Warnings — read these

- **Never flash an `init_boot` image to `vendor_boot`** (or the other way
  around). They are different partitions with different ramdisk roles.
- **Never flash** `preloader`, `nvram`, `nvdata`, `modem` or `persist`.
  A bad flash there can hard-brick the phone and erase calibration data.
- Unlocking the bootloader erases user data.
- Verify with `sha256sum -c SHA256SUMS` before every flash.
- These are unofficial builds — proceed at your own risk.

## Binary artifacts

Release files are hosted on
[GitHub Releases](https://github.com/bigfguy8/TWRP-Lava-Play-Ultra-lxx521-KernelSU/releases),
not in Git. Only text sources, configuration, `SHA256SUMS` and docs are
tracked here.

Credits: KernelSU-Next, Magisk (magiskboot), TWRP, and the lxx521 device tree
by fahimfrk.
