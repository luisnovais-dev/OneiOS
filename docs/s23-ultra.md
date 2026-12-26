# Galaxy S23 Ultra (SM-S918B): notes of this fork

The upstream host row is `galaxy-s23-ultra` ([profile](../profiles/host-galaxy-s23-ultra-sm8550.toml),
[s23.md](s23.md)). This page records one `SM-S918B`, read over adb as root on 2026-12-26. The first OneiOS iKernel session on it reached the Home Screen and returned to One UI
(see [Boot 1](#boot-1-2026-12-26-ikernel-ios-273-24c69)).

## Device facts (read on the phone)

| Item | Value |
|---|---|
| Model / codename | `SM-S918B` / `dm3q` |
| SoC / board | `SM8550` (soc0 revision 2.0) / `kalama` |
| Android | 17 (One UI 9.0), `CP2A.260605.016.S918BXXSAGZK4`, security patch 2026-11-05 |
| Kernel | `5.15.197-android13-8-34343818-abS918BXXSAGZK4` |
| Bootloader | locked (`vbmeta` locked, verified boot green, warranty bit 0) |
| Root | temporary (lost on reboot), KernelSU `samsung-v2.2`; SELinux enforcing. See below |
| CPU | cpu0-2 Cortex-A510 (2.016 GHz), cpu3-4 A715 and cpu5-6 A710 (2.803 GHz), cpu7 X3 (3.36 GHz); `core_ctl` on cpu0, cpu3, cpu7; 4 KiB pages |
| GPU | Adreno740v2, `/dev/kgsl-3d0`, max 719 MHz |
| Virtualization | `/dev/gunyah` present (root only), no `/dev/kvm` |
| RAM / data | 11 309 740 kB `MemTotal` (12 GB model) / 222 GB |
| Panel | modes up to 1440x3088 at 120 Hz; was set to 1080x2316 when read |

`CPU` core names follow each core's MIDR part number.

## Root

Rooted without unlocking the bootloader, following the guide of
[dtechterminal/s23-ultra-tweaks](https://github.com/dtechterminal/s23-ultra-tweaks#-what-you-need):
[DFRoot](https://github.com/diabl0w/DFRoot) plus its
[KernelSU app](https://github.com/diabl0w/KernelSU/releases/tag/samsung-v2.2), then **LAUNCH ROOT** in DFRoot.
Nothing is flashed. The `s23_ultra_tweaks` module of that project was installed when the facts above were read.

## Installed iOS image

The phone holds the ASoftware app's image set, iOS 27.0.1 `24A446` (iPhone18,2). OneiOS iKernel prepares its root
from `24B156` or `24C69` (see [building.md](building.md)), so this image is not used for iKernel here.

## Against upstream reports

- Issue [#531](https://github.com/akshaynexus/OneiOS/issues/531): `SM-S918U1` on `S918U1UEU8GZIF` reported
  iOS 27.3 in iKernel with Home Screen, touch, GPU acceleration and return (runtime 0.1.114). A different model and
  firmware from this unit.
- Issues [#567](https://github.com/akshaynexus/OneiOS/issues/567) and
  [#598](https://github.com/akshaynexus/OneiOS/issues/598): reports from `SM-S918B` on `S918BXXSAGZK4`, this unit's
  firmware, marked broken. Their cause is not established here.

## Other port run on this phone

The ASoftware iOS app's rooted mode was run on this phone before this fork. Its logs name the engine
`bin/xnuhost` and a Darwin 25.5.0 kernel: that is hosted XNU in a takeover session, **not** iKernel.

## Development hosts

| Need | macOS (Apple Silicon) | Linux Mint |
|---|---|---|
| Rust | rustup, targets `aarch64-linux-android`, `aarch64-unknown-none`; `rustfmt`, `clippy` | same |
| Android NDK 28.2 | `~/Library/Android/sdk/ndk/28.2.13676358` | `~/Android/Sdk` or `NDK` |
| iOS user-space parts | Xcode with the iOS platform | xtool and an Xcode `.xip` |
| Reading APFS volumes | `hdiutil` | `apfs-fuse` |
| Kernel toolchain | Xcode clang | `libdispatch-dev libblocksruntime-dev` |

Full list: [building.md](building.md), section 0. The Linux column is from that page and has not been tried here.
