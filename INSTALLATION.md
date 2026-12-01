# Evolution X — Installation Guide

Redmi 13C / POCO C65 (gale/gust)
Android 17 | Vanilla | Kernel 4.19

## Requirements

- Unlocked bootloader.
- Latest Android Platform Tools.
- A computer and a reliable USB cable.
- At least 50% battery.
- Backup of all important data.

## Downloads

Download the ROM, boot.img and dtbo.img from the
[same release](https://github.com/dewil-dev/evolution_gale_releases/releases/tag/v12.4).

## Clean Installation

A clean installation will erase all user data.

1. Reboot into Fastboot mode:

   ```bash
   adb reboot bootloader
   ```

2. Flash the recovery-containing boot image and DTBO:

   ```bash
   fastboot flash boot boot.img
   fastboot flash dtbo dtbo.img
   fastboot reboot recovery
   ```

3. In recovery, select Factory Reset > Format Data.
4. Select Apply Update > Apply from ADB.
5. Sideload the ROM:

   ```bash
   adb sideload EvolutionX-17.0-20261201-gale-12.4-Vanilla-Unofficial.zip
   ```

6. Reboot into the system, or follow the GApps instructions below.

## Installing GApps (Optional)

BiTGApps ARM64 Android 17 CORE is recommended.

1. After sideloading the ROM, reboot into recovery.
2. Select Apply Update > Apply from ADB.
3. Sideload the compatible GApps ZIP.
4. Reboot into the system.

Install GApps before the first system boot.

## Updating from Beta 3

A clean installation is recommended.
Dirty flashing has not yet been verified for this release.

## Important Notes

- Do not relock the bootloader.
- Do not flash images intended for other devices.
- Do not flash vbmeta images unless specifically instructed.
- Root is not included.
- The first boot may take several minutes.
- This build is signed with AOSP test keys.

## Reporting Bugs

Please include your device codename, ROM version,
kernel version, steps to reproduce the issue and logcat.

```bash
adb logcat -b all -d > logcat.txt
```

