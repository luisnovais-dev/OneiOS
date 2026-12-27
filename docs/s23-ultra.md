# Galaxy S23 Ultra (SM-S918B): notes of this fork

The upstream host row is `galaxy-s23-ultra` ([profile](../profiles/host-galaxy-s23-ultra-sm8550.toml),
[s23.md](s23.md)). This page records one `SM-S918B`, read over adb as root on 2026-12-26. The first OneiOS iKernel session on it reached the Home Screen and returned to One UI
(see [Boot 1](#boot-1-2026-12-26-ikernel-ios-273-24c69); point by point in Portuguese, with the issues, in
[s23-ultra-boot1.md](s23-ultra-boot1.md)).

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

## Boot 1 (2026-12-26, iKernel, iOS 27.3 24C69)

OneOS app 0.5.243, runtime 0.1.120 (`e4d40073cb95`), `engine=ikernel`, takeover, `ram=all`, 3088x1440 at 120 Hz,
`native-cellular=0` (default). Session 13:08:59 to 14:26:39. One boot, observed on the phone by its owner and
checked against `xnuhost.log`, `logcat` and `dmesg` (logs kept outside the repo).

From the tap on "Switch to iOS": boot screen 4:05 (includes the first root preparation), Apple logo 4:22, lock
screen 5:57.

| Area | Seen |
|---|---|
| Boot, touch, buttons, S Pen | Home Screen; swipes, pinch, volume, power and S Pen with no noticeable delay |
| GPU / Metal | UI and apps render through reims-vgpu and metal2vulkan (Metal to Vulkan) on KGSL; presents all `ok` |
| Audio, haptics, brightness, battery | work; auto-brightness changes the panel; battery percent matches |
| Wi-Fi, Safari, App Store browsing | work |
| Keyboard, rotation | work; redraw stutters after a rotation |
| Return (Volume Up + Down, 3 s) | works; the kernel did not reboot, Android userspace restarted (about 22 s) |
| Camera | preview on all cameras and flashlight work; capture faults below |
| Apple Account | App Store sign-in: "Verification failed" |
| Cellular | not available: off by default in iKernel (`native-cellular=1` with `sync-v54` not tried) |
| Face ID, raise to wake | do not work |

Faults seen:

- A freeze of several seconds around 13:24. The log shows about 13 s with almost no frames. Cause unknown.
- At about 14:08 SpringBoard aborted (`BLS DSM watchdog: transition to displayMode:Off`) after heavy Maps use and
  came back at the lock screen.
- Maps: slow first open, then wrong colors on the panel (water alternates yellow and blue) while the iOS screenshot
  of the same screen is correct. Cause unknown; every swap in the log is `BGRA`.
- Memory pressure: jetsam shed widgets, posters and WebKit processes (415 log lines, memory levels 7 to 11).
  Widgets stayed loading and Safari reloaded the page on YouTube. That the shedding causes those two is a guess.
- Camera app: RAW capture ends it (`rawFileType must be present in self.availableRawPhotoFileTypes`); it also ended
  with `Output can't be nil`, and the log has `RAWN guest render failed`. Seen on the phone: stills only at 48 MP on
  wide and ultra-wide, none on telephoto, rear video only at 120 fps on the main camera, front video does not play.
- Photos: the share sheet and panorama hang; iOS's watchdog ends the app (`0x8BADF00D`). Safari's share sheet
  renders; AirDrop shows a blank sheet.
- Heat: case 51.8 C and SoC 91.1 C at most (below the 55 C return limit).
- Kernel log: `kgsl ... CP: AHB bus error` repeats through the whole session (about 7,900 lines). Effect unknown.

## Boot 2 (2026-12-26, iKernel, iOS 27.3 24C69, runtime 0.1.122): apps abort on launch

App 0.5.259, runtime 0.1.122 (`cb8039f2a91a`), updated over the boot 1 install, same settings. Session about 19:38 to
20:22:57, returned with the volume chord.

From the start of the session: Apple logo 1:10, lock screen 1:30, Home Screen 1:36.

- Safari, Maps and `WidgetRenderer_Default` abort on launch with `_container_init(): unexpected error type: 76`
  (`abort_with_payload`, namespace 18). Counts over the session: WidgetRenderer_Default 10036, MobileSafari 5,
  StickerPickerService 5, Maps 1, `pivtoken` 1, `secelemtoken` 1. Boot 1 (runtime 0.1.120) had none.
- Strong lag at 19:43 and from 20:20, widgets not loading (only Weather, Maps and Screen Time showed). Host CPU was
  about 600% of 800% and clocks below maximum; case 46.5 C at most. That the relaunch loop causes the load is a guess.
- Memory was not the cause: 5.7 GB available at 20:22 and no jetsam line.
- Upstream [#630](https://github.com/akshaynexus/OneiOS/issues/630) reports the same after updating to 0.1.122 on an
  S24 Ultra, and a comment there on a Galaxy A57 says 0.1.121 worked.
- Suspects, new in 0.1.122 and not tested: `8f21ee38` (Sandbox call `0x43`), `38ebb243` (container adoption),
  `cdc8471a` (read policy on existence queries).

## Test boots of the launch abort (2026-12-26, runtime 0.1.122, iOS 27.3 24C69)

Only `runtime/bin/ikernel` was replaced; each build is `cb8039f2` with one change.

- Without the Sandbox call `0x43` block (`8f21ee38`): no error 76 abort, but Safari (twice) and News still ended, with
  `createDirectoryAtURL... URL is nil`. iOS's log showed `containermanager` answering `INVALID_PERSONA` to them.
- With the block kept and received Mach messages no longer carrying a voucher (`13cbd61a`, one line in
  `runtime/ikernel/src/ipc.rs`): Safari, Maps and News open. At 21:11, about three minutes into the session, the
  runtime log had no abort and no guest process death, and iOS's log had no `INVALID_PERSONA` line. Maps still shows
  swapped colors, as at boot 1.
- Inferred from the code, not proven: `containermanager` asks the voucher for `BANK_PERSONA_TOKEN`, which `ikernel`
  does not answer. The fix to try is answering it and keeping the delivery.
- With the upstream fix instead (`6e806057` and `ba09643e` merged, voucher delivery kept): Safari, Maps and News
  open. At 21:21 there was no error 76, no guest process death and no `INVALID_PERSONA` line. The two persona unit
  tests passed on the phone. The cause is the UID 501 persona unique string that `ikernel` seeded as `mobile`.
  The `BANK_PERSONA_TOKEN` inference above was not the needed fix: delivery works once the name matches.
- These are test binaries, not a release. Runtime 0.1.122 as published still has the fault on this phone.

## Test run with the upstream persona fix (2026-12-26, 21:25 to 21:35)

`ikernel` from `cb8039f2` plus `6e806057` and `ba09643e`; the rest of the stage is 0.1.122. Times are what the user saw.

- Works: Safari and YouTube; widgets reload quickly; Maps is much more responsive; waking after lock is much better;
  audio and Wi-Fi; the Apps page of the App Store loads (it failed before).
- Camera: after leaving the camera and coming back, the telephoto takes no photo and switching cameras fails; video
  is as before. The log has `cameracaptured` ending four times on `NSInvalidArgumentException`, `Output can't be nil`.
- Panorama loads slowly and lags.
- Share: still faulty. AirDrop from Safari now opens its page but does not find a nearby MacBook Air M1.
- App Store sign-in: `verification failed`. iOS's log has `AKAnisetteError -8004` and `AKUnderlyingADIErrors -45062`.
  Only `ikernel` was replaced, so upstream's sign-in work may be incomplete here.
- Mobile data: not working.
- Heat: very hot while switching camera modes. Over the session the case reached 52.6 C and the battery 46.8 C.
- No error 76 and no system app launch failure.

## App Store sign-in: log analysis (2026-12-26, fork issue #10)

From the log of the 21:25 test run. That session injected the 0.1.122 Apple ID shim (from the runtime) and ran the
`sapd` services of the kit installed on 2026-12-26 at 12:58, before 0.1.122 was published; only `ikernel` was replaced.

Seen in the logs:

- The staged kit was ready and the shim was injected into `akd`, `accountsd` and the store processes.
- The shim refused three hooks with "unexpected ABI", among them
  `-[AKAnisetteProvisioningService refreshBAADeviceTokenWithCompletion:]` (encoded `Vv24@0:8@?16`).
- Store processes failed to make Anisette headers with -45061.
- Twice, `akd` asked for the auth mode, the answer was HTTP 433, `akd` ran `EraseAnisette`, CoreADI returned -45062 and
  the sign-in ended with `AKAnisetteError -8004`. These are the only two 433 answers and the only two erases.

Inferred, not proven: 433 asks the device to provision again, and it cannot, because the erase runs in the local
CoreADI, which cannot finish a provisioning here ([userland.md](userland.md) 4e). Why Apple answered 433 is not
established.

Upstream [`67e7fafa`](https://github.com/akshaynexus/OneiOS/commit/67e7fafa) (#626) is not in the `v0.1.122` tag. It
accepts the oneway hooks, describes the provisioned machine in sign-in requests, sends the store's provisioning steps
to `oneios-anisetted` and moves the store sign-in to another client. Upstream saw sign-in work on an S24 Ultra, iOS
27.3. It does not send `akd`'s own `eraseAnisetteWithCompletion:` to the provider, so -45062 can still appear if Apple
answers 433 again.

Next: test runtime and kit 0.1.123 on this phone. On 2026-12-27 the runtime 0.1.123 was staged and the kit was
still the old one. Proof lines: no "unexpected
ABI" for the `AKAnisetteProvisioningService` hook, no `status code: 433`, no `-45062`, and a signed-in account.

### Test with runtime and kit 0.1.123 (2026-12-27): sign-in still fails

Runtime 0.1.123 and `sapd-kit-0.1.123` (fetched on the phone with `oneios-tool sapd kit-fetch`; the old kit is kept
as `sapd-kit.anterior`). The owner tried to sign in to the App Store and it failed.

- The kit was ready and the filtered iOS log has no "unexpected ABI" line.
- The auth mode request still got HTTP 433 twice, and both times `akd` ran `EraseAnisette`, got -45062 and reported
  `AKAuthenticationError -7029`.
- The password sheet then completed, and at 10:48:21 UTC `akd` sent the SRP request with the provider's machine. At
  10:48:22 it failed (`com.apple.AppleIDAuthSupport` 2; the status is private), `akd` tried to erase Anisette, got
  -45062 again and showed that error. The owner saw "Verification failed".

Open: why Apple rejects these requests (433 and the SRP failure). `akd`'s erase does not go to `oneios-anisetted` as
the store's does; sending it there is the next fix to try. Whether a new provisioning would then be accepted is not
known.

A fix to try is in the shim: `akd`'s erase now asks `oneios-anisetted` to provision again
([sapd.md](sapd.md)). Built and host-tested; not yet run on the phone.

A runtime file replaced by hand is refused by the switch ("changed since it was staged"). To try a changed file,
copy the phone's whole `runtime/`, put the file and its `runtime.json` entry in the copy and run
`oneios-tool phone stage runtime-asis DIR` with iOS stopped.

Second attempt with that shim (2026-12-27 11:25 UTC): the hook ran on the first 433 and the provider request returned 0.
Four loopback calls in the shim (`oneios_signin_provider_request`, `_nac_signature`, `_machine`, `_note`, from
upstream `67e7fafa`) passed a duration where `oneios_loopback_http_request` takes a monotonic deadline, so each one
failed before connecting: sapd's log had no `note:` line, the phone's serial was never replaced by the provider's,
and `/reprovision` never arrived. Fixed and built; not yet run on the phone.

Test with the deadlines fixed, on runtime 0.1.124 (2026-12-27 12:05 UTC): on the first 433 the provider provisioned
again (200) and sapd's log got the note. A second 433 followed 31 s later, the password request went out with the
provider's machine at 12:06:22 and the owner saw "Verification failed". That request's answer had not reached the
stored log when it was read, so why sign-in still fails is not known.

## Camera stills (issue #7), analysis of the 21:25 run

From `xnuhost.log` and iOS's log of the run above. Upstream `main` up to `802e49da` (0.1.123) changes no camera code.

- **Telephoto and ultra-wide stills, cause found.** The only two stills of that session logged `RAW16 guest render
  failed`, and no photo came out. The 5x lens of this phone is a 10x one (230 mm against 22 mm equivalent), so the
  host answers the 5x request with ratio `5/10.3`, sent to the HAL as 0.5. The RAW header carried that ratio as the
  crop, and both guest renderers (`system_raw.inc`, `raw.inc`) refuse a crop below 1. The ultra-wide gets 0.79 the
  same way. `runtime/bridges/camera/backend_hal/raw.rs` now clamps the header's crop to 1 or more. The helper
  cross-compiles; its unit tests link but have not run, and it has not run on the phone.
- **Still open: the 10x lens stands in for 5x.** Choosing 5x shows the 10x view. The provider's zoom table assumes
  13, 24, 70 and 120 mm lenses.
- **Still open: `Output can't be nil`.** Four `cameracaptured` aborts, the first while Camera changed from Spatial
  Photo to Panorama. Frame 11 of each stack is the return from the original still-sink initializer called by
  `oneios_init_still_sink` (`still_ports.inc`; symbol and disassembly of the installed `ISP.mediacapture`), so
  CMCapture throws while it builds the still pipeline. Which source port has no output there is not known.
- **Still open: RAW ends the Camera app** (`rawFileType`, boot 1). Not repeated in this run and not analysed.

## Development hosts

| Need | macOS (Apple Silicon) | Linux Mint |
|---|---|---|
| Rust | rustup, targets `aarch64-linux-android`, `aarch64-unknown-none`; `rustfmt`, `clippy` | same |
| Android NDK 28.2 | `~/Library/Android/sdk/ndk/28.2.13676358` | `~/Android/Sdk` or `NDK` |
| iOS user-space parts | Xcode with the iOS platform | xtool and an Xcode `.xip` |
| Reading APFS volumes | `hdiutil` | `apfs-fuse` |
| Kernel toolchain | Xcode clang | `libdispatch-dev libblocksruntime-dev` |

Full list: [building.md](building.md), section 0. The Linux column is from that page and has not been tried here.
