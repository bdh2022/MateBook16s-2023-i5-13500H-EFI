# Huawei MateBook 16s 2023 - Core i5-13500H Hackintosh EFI

**[中文说明与升级步骤](README_CN.md)** · [下载 EFI / Download](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/tag/efi-2026-12-29) · [SHA-256](SHA256SUMS.txt)

**中文摘要**　12 月 29 日版加入 `gfxrst=1`。本机核显初始化从 10.59 秒降至 2.59 秒，内核启动至桌面就绪从 26.09 秒降至 16.90 秒。已有可用 EFI 可只修改启动参数。[中文说明](README_CN.md)提供实测条件、升级和还原步骤。**公开包未包含个人 SMBIOS 信息，使用前请备份并填入自己的信息。**

This public EFI is based on one Huawei MateBook 16s 2023 with an Intel Core i5-13500H and Iris Xe graphics. Back up your working EFI and supply your own SMBIOS identifiers before use.

## 2026-12-29 update

- Added `gfxrst=1` for WhateverXe 0.8.6 to skip copying the boot framebuffer at the native display resolution. Metal remained available.
- Enabled `SMCLightSensor.kext`. Previous ambient light sensor errors were absent in the first minute of the retest.
- Updated `SSDT-BAT0.aml` to recheck unusually low battery readings on AC power and `SSDT-HWEC-QUIET.aml` to limit duplicate power notifications.
- Restored the boot file to `EFI/BOOT/BOOTx64.efi`. The OpenCore and kext binaries are unchanged.

| macOS Tahoe 26.7.5 on AC power | Before | With `gfxrst=1` |
|---|---:|---:|
| Kernel start to root device ready | 2.32 s | 2.26 s |
| WindowServer GPU registration to first internal modeset | 10.59 s | 2.59 s |
| Kernel start to desktop ready | 26.09 s | 16.90 s |

Only the boot argument changed between these two runs. One post-change boot was measured. Timings exclude firmware and OpenCore. Login affects the desktop time. An occasional earlier delay before root device lookup remains unconfirmed.

To try the display change alone, append `gfxrst=1` to your existing `boot-args` under `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82`. Replace any existing `gfxrst` value. Reboot and check your displays and wake behavior. Restore the previous arguments to undo the change.

Download `MateBook16s-2023-i5-13500H-EFI-public.zip` and `SHA256SUMS.txt` from [release assets](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/tag/efi-2026-12-29). Run `shasum -a 256 -c SHA256SUMS.txt` in the download directory. GitHub’s automatic source archives contain only the repository files.

## Tested report

- macOS Tahoe 26 installation and desktop boot reported working.
- Intel Iris Xe display, external display, speaker, Wi-Fi, Bluetooth, battery status, brightness, touchpad, touchscreen and USB ports reported working.
- Lid sleep/wake reported working after enabling S0ixStandby, DeepIdleInputWake and SSDT-DEEPIDLE.
- PC10 residency reported at 99% in three user tests. Wake time varied, about 2.9-14.7 seconds.
- Wired headset microphone input works, but 3.5 mm headset audio output is not detected.
- Internal Intel SST digital microphone is not supported in the upstream configuration.

These results are from one machine and are not guaranteed on other hardware revisions, macOS builds or firmware settings.

## Before use

This public config intentionally has blank SMBIOS identity fields. It is not ready to boot as-is. Generate unique values for PlatformInfo -> Generic -> MLB, ROM, SystemSerialNumber and SystemUUID for your own machine with GenSMBIOS. Do not reuse another person's values. Keep personal identifiers out of public commits.

Back up the working EFI before testing. Adapt BIOS settings, ACPI and device mappings for the exact laptop. Keep a recovery path available. This repository omits EFI/Microsoft and does not include a Windows boot manager.

## Main configuration

- OpenCore config uses the external GoldenGate picker.
- CPU identity spoof is set to Ice Lake, based on the user's tested configuration.
- S0ixStandby and DeepIdleInputWake are enabled.
- CpuTopologyRebuild is present but disabled.
- Debug boot output is disabled.
- System serial, MLB, UUID and ROM have been removed from this public copy.

## Upstream references

- [Huawei MateBook 16s 2023 Hackintosh project](https://github.com/guojunwh/Huawei-MateBook-16s-2023-Hackintosh)
- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [WhateverXe](https://github.com/brandonedley/WhateverXe)
- [VirtualSMC](https://github.com/acidanthera/VirtualSMC)
- [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)

## License and attribution

Driver bundles and utilities remain subject to their individual upstream licenses. Keep their bundled license files. This EFI bundle is shared for educational and personal testing. Verify upstream license terms before redistributing modified binaries.
