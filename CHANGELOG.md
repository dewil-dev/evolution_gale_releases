# Evolution X 12.4 — Beta 1

Release date: 2026-11-29

## Added
- Initial Evolution X 17 bring-up for gale.
- Vanilla build configuration.
- KFENCE memory safety support.
- LZ4 ramdisk decompression support.
- Pinned source manifests.

## Changed
- Adapted device tree for Evolution X 12.4.
- Migrated to Linux 4.19.325 Mayuri kernel.
- Updated FM radio package dependencies.
- Adapted partition reservation configuration.

## Fixed
- Redundant SELinux wakeup contexts.
- Conflicting NFC and Secure Element file contexts.
- Kernel configuration compatibility with VINTF requirements.

## Build information
- Android: 17
- Security patch: November 2026
- Build variant: userdebug
- Build type: Unofficial
- GApps: Not included
- Signing: AOSP test keys

## Validation
- Build completed successfully.
- VINTF compatibility checks passed.
- ZIP integrity verified.
- SHA256 checksum verified.

## Known limitations
- First boot and hardware functionality are pending validation.
- NFC, VoLTE, FM radio and gust compatibility are unverified.
- Not recommended for daily use yet.

## Credits
- Evolution X Team
- LineageOS Team
- Mayuri-Chan
- Chizuui
- Mixilver
- All upstream contributors

Maintainer: dewil-dev
