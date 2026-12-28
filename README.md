# Huawei MateBook 16s 2023 - Core i5-13500H Hackintosh EFI

A public, sanitized EFI example based on a user-tested configuration for Huawei MateBook 16s 2023 (i5-13500H). This is an independent device configuration. See the upstream project in the references below.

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
