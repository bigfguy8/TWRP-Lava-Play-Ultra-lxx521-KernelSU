# KernelSU-Next for Lava Play Ultra 5G (lxx521)

**Root access delivered via patched `init_boot` ramdisk. No TWRP recovery images are produced.**

This repository provides **KernelSU-Next root access** for the Lava Play Ultra 5G (lxx521 / MT6878). The workflow builds a patched boot image with KernelSU embedded, the KSUD daemon, and the Manager APK.

## ⚠️ Workflow Status: KernelSU-Only

The TWRP `vendor_boot` build has been **removed** from the workflow. The current workflow (`build-lxx521.yml`) produces **KernelSU root only** and consistently succeeds in ~15 seconds (down from 10-70+ minutes with TWRP).

**8 consecutive successful workflow runs** (Run #47166951326, #47166354652, #47163695189, #47156650422, #47123050573, ...)

## 📦 What's Built

The workflow `.github/workflows/build-lxx521.yml` produces 5 artifacts:

| Artifact | Size | Description |
|----------|------|-------------|
| `init_boot-patched.img` | 8MB | **Patched boot image** with ksuinit + LKM + kernelsu.ko |
| `init_boot_stock.img` | 8MB | **Stock boot image** for rollback |
| `kernelsu-lkm-android14-6.1.ko` | 541KB | **Kernel module** (LKM) |
| `kernelsu-manager.apk` | 16MB | **Manager APK** (`com.rifsxd.ksunext`) |
| `ksud-aarch64-linux-android` | 7MB | **KSUD daemon** binary |

**All 5 artifacts are verified with `sha256sum -c SHA256SUMS` on every successful run.**

## 🛠️ Workflow

- **Single job**: `KernelSU-Next init_boot`
- **Trigger**: `workflow_dispatch` (manual only)
- **Duration**: ~15 seconds
- **Hardening**: `cancel-in-progress: true`, `curl -fSL --retry 3`, ANDROID! magic header validation
- **TWRP job**: Removed (eliminated 7+ unbound variable errors)

## 📦 Version Policy

- **Canonical version**: `v3.4.2` (KernelSU-Next v3.4.2)
- **LKM, manager APK, and ksud always match** (from one release)
- **KMI**: `android14-6.1` (pinned)
- **Manager package**: `com.rifsxd.ksunext` (v3.4.2; old `me.weishu.kernelsu` v3.3.1 stays installed separately)

**Release**: [v1.0-ksu-lxx521](https://github.com/bigfguy8/TWRP-Lava-Play-Ultra-lxx521-KernelSU/releases/tag/v1.0-ksu-lxx521)

## 📋 Before You Flash

1. **Back up stock partitions** - Keep a copy of your device's stock `init_boot_a` (`51ff3ad4...` hash). Never use the Release `init_boot_stock.img` (`02a6819...`) as the rollback image - use your on-device backup only.
2. **Verify downloaded files**:
   ```bash
   sha256sum -c SHA256SUMS
   ```
   All 5 lines must say `OK`.
3. **Battery**: 70% or better
4. **Bootloader**: Unlocked
5. **Active slot**: Should report `a`
   ```bash
   fastboot getvar current-slot
   ```

## ✅ Install (Root)

```bash
fastboot flash init_boot_a init_boot-patched.img
fastboot --set-active=a
fastboot reboot
```

Then install the matching **v3.4.2** KernelSU-Next manager APK from the same build. It installs as **`com.rifsxd.ksunext`** (the old `me.weishu.kernelsu` app stays installed separately). **Open the new app once** — it contains `lib/arm64-v8a/libksud.so` and extracts `/data/adb/ksud`. After reboot, check that the module system is alive:

```bash
adb shell "ls -l /data/adb/ksud /data/adb/modules 2>/dev/null"
adb shell "dumpsys package com.rifsxd.ksunext | grep versionName"
```

Once `com.rifsxd.ksunext` shows active root and a populated `/data/adb/modules`, the legacy `me.weishu.kernelsu` v3.3.1 app can be uninstalled. If `ksud` is missing, install/open the v3.4.2 app once; if root is missing entirely, reflash the `init_boot` produced by the workflow above.

## 🔄 Recovery / Rollback

To remove root, flash **your own stock backup** for the active slot:

```bash
fastboot flash init_boot_a /path/to/your/stock/backup.img
fastboot --set-active=a
fastboot reboot
```

**Never use the Release `init_boot_stock.img` (`02a6819...`) as this device's rollback image.** Always use your on-device backup with hash `51ff3ad4...`.

Do not flash `init_boot_stock.img` from this repo to a slot unless its hash matches your backup — slots can differ.

## ⚠️ Warnings

- **Never flash an `init_boot` image to `vendor_boot`** (or the other way around). They are different partitions with different ramdisk roles.
- **Never flash** `preloader`, `nvram`, `nvdata`, `modem` or `persist`. A bad flash there can hard-brick the phone and erase calibration data.
- Unlocking the bootloader erases user data.
- **Verify with `sha256sum -c SHA256SUMS` before every flash.**
- These are unofficial builds — proceed at your own risk.

## 📦 Binary Artifacts

Release files are hosted on [GitHub Releases](https://github.com/bigfguy8/TWRP-Lava-Play-Ultra-lxx521-KernelSU/releases), not in Git. Only text sources, configuration, `SHA256SUMS` and docs are tracked here.

## Installation Flow Summary

```
1. Run workflow → download 5 artifacts (verified with SHA256SUMS)
2. Flash init_boot-patched.img via fastboot
3. Reboot, open v3.4.2 manager APK (com.rifsxd.ksunext)
4. Confirm root/modules active
5. Optionally uninstall legacy me.weishu.kernelsu v3.3.1
6. To remove root: flash your stock backup via fastboot
```

## Credits

KernelSU-Next, Magisk (magiskboot), and the lxx521 device tree by fahimfrk.