# Huawei MateBook 16s 2023 · Core i5-13500H Hackintosh EFI

**[简体中文 · 安装与实测](README_CN.md)** · English　|　**[下载 EFI / Download ZIP](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/download/efi-2026-12-31-usb/MateBook16s-2023-i5-13500H-EFI-public.zip)** · [SHA-256](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/download/efi-2026-12-31-usb/SHA256SUMS.txt) · [Releases](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases)

**macOS Tahoe 26.7.5**　·　**OpenCore 1.0.9**　·　**Intel Iris Xe**　·　**MacBookPro16,2**

**中文速览**　i5 实机可用 Metal、外接显示器、扬声器、内置双麦、3.5 mm 耳机输出、USB 端口、Wi-Fi、蓝牙和合盖唤醒。首次使用请先备份并填写自己的 SMBIOS 信息。[查看中文指南](README_CN.md)

> [!IMPORTANT]
> **2026-12-31 USB edition** · Builds on the December 30 edition: adds `TGLDmic.kext` 0.9.4 with the `-tgldmic` boot argument, replaces `VoodooHDA_BL.kext` with the SN6140 jack auto-switch build, and replaces the placeholder `UTBDefault.kext` with a custom `UTBMap.kext` port map. All other EFI files are unchanged. New users must supply their own identifiers before booting.

[Hardware](#hardware) · [Compatibility](#compatibility) · [Quick start](#quick-start) · [Function keys](#function-keys) · [Boot and power management](#boot-and-power-management) · [Audio fixes](#audio-fixes) · [USB mapping](#usb-mapping) · [Package layout](#package-layout)

## Hardware

| Component | Tested hardware | Driver or configuration |
| --- | --- | --- |
| CPU | Intel Core i5-13500H · 4P + 8E · 12 cores, 16 threads | XCPM, SSDT-PLUG-ALT, CpuTopologyRebuild disabled |
| Graphics | Intel Iris Xe · `8086:A7A0` | WhateverXe 0.8.6 and a separate WhateverXe Graphics 0.4.5 installation |
| Memory and storage | 32 GB · WD PC SN740 NVMe | NVMeFix 1.1.4 |
| Wireless | Intel CNVi · `8086:51F1` | ForbiddenItlwm 0.5.4, IntelBluetoothFirmware, IntelBTPatcher, BlueToolFixup |
| Audio | Intel cAVS/HDA · `8086:51CA` | VoodooHDA_BL 3.7.1 with SN6140 jack auto-switch |
| Microphone array | Intel SST DMIC · `8086:AE20` | TGLDmic 0.9.4 in the EFI, plus the HAL plug-in |
| USB | Intel XHCI · `8086:51ED`, Thunderbolt · `8086:A71E` | USBToolBox 1.2.0 with UTBMap, 10 ports |
| Input | PS/2 keyboard, I²C touchpad and touchscreen | VoodooPS2Controller, VoodooI2C, VoodooI2CHID |
| Boot and OS | OpenCore 1.0.9 · GoldenGate picker | MacBookPro16,2 · Tahoe 26.7.5 (25G450) |

## Compatibility

| Feature | Status | Notes |
| --- | --- | --- |
| Graphics, brightness, external display | ✅ Working | Metal reported with the matching graphics package |
| CPU power management | ✅ Working | All 16 logical CPUs showed activity. macOS may report 16 cores |
| Wi-Fi and Bluetooth | ✅ Working | Tested on Intel wireless hardware |
| Keyboard, touchpad and touchscreen | ✅ Working | Custom key actions require separate bindings |
| Battery and charging status | ✅ Working | Extra checks for unexpectedly low readings on AC power |
| Speakers and wired headset mic | ✅ Working | 3.5 mm headset output is listed separately |
| Lid sleep and wake | 🟡 Partial | PC10 reached 99% in three tests. Wake took about 2.9–14.7 seconds |
| USB | ✅ Working | Custom USBToolBox + UTBMap: 8 XHCI ports and 2 Thunderbolt ports, including the internal camera and Bluetooth |
| Startup and display | 🟡 Monitoring | Occasional root-device delay. One black screen during a separate battery patch trial. That patch was reverted |
| 3.5 mm headphone output | ✅ Working | A four-pole headset switches output automatically; unplugging returns to the speakers |
| Internal digital microphones | ✅ Working | TGLDmic 0.9.4 with its HAL plug-in; select the input in Sound settings |

## Quick start

1. **Download the [release assets](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/tag/efi-2026-12-31-usb).** Save `MateBook16s-2023-i5-13500H-EFI-public.zip` and `SHA256SUMS.txt` together. GitHub's automatic **Source code** downloads contain only repository documentation and checksums. Run the command below in the download directory and look for `OK`.
2. **Set up SMBIOS.** Open `EFI/OC/config.plist` and supply unique `SystemSerialNumber`, `MLB`, `SystemUUID` and six-byte `ROM` values under `PlatformInfo → Generic`. All four have been cleared. [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) can generate identifiers for MacBookPro16,2. Keep the personalized configuration private.
3. **Test from USB first.** Back up the original EFI and preserve `EFI/Microsoft` on dual-boot systems. Verify that the USB EFI partition contains `EFI/BOOT/BOOTx64.efi` and `EFI/OC/config.plist`. Test the display, input devices, storage, sound and sleep before changing the internal disk.
4. **Check system requirements.** The test machine also runs [WhateverXe Graphics 0.4.5](https://github.com/b00t0x/WhateverXe-Graphics/releases), installed separately. Check upstream OS compatibility. Review the security settings before adopting this configuration, including `-allow3d`, AMFIAnchor, `SecureBootModel=Disabled` and a non-default `csr-active-config`.
5. **Install the microphone HAL plug-in.** Download `TGLDmic-0.9.4.pkg` from [TGLDmic v0.9.4](https://github.com/adjirade/IntelSST-DMIC/releases/tag/v0.9.4) and install it, then choose `Internal Microphone (TGLDmic)` under System Settings → Sound → Input. Move any existing `OhMyDSP.driver` out of the HAL folder first; the two cannot be enabled together. Without the plug-in the microphone input does not appear; other features are unaffected.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

## Function keys

Enable standard function keys in macOS Keyboard settings. With the Fn light on, use F1–F12. With the light off, use the printed icons. Check the translated key in a shortcut field if your firmware differs.

| Key | Icon mode | Suggested action |
| --- | --- | --- |
| F1–F2, F3, F4–F6 | Brightness, keyboard light, volume | The EC controls keyboard lighting |
| F7 | F17 | Bind mute for the current input device |
| F8, F10, F11 | F18, F19, F13 | Bind Mission Control, an app or a screenshot |
| F9 | F16 | Create a Toggle Wi-Fi shortcut and press F9 when assigning its hotkey |

The EFI maps keys. Local automation and user preferences are separate and excluded from the ZIP.

## Boot and power management

### Internal display

With `Resolution=Max`, the following pair of AC-powered boots differed only in `gfxrst=1`. Timings exclude BIOS and OpenCore. The intervals overlap.

| Interval | Before | With `gfxrst=1` |
| --- | ---: | ---: |
| Kernel start → root device ready | 2.32 s | 2.26 s |
| WindowServer GPU registration → first internal modeset | 10.59 s | 2.59 s |
| Kernel start → desktop ready | 26.09 s | 16.90 s |

After restoring the battery table included here, two later boots reached the desktop in 17.85 s on AC and 18.20 s on battery. Login affects this measurement. If display changes cause a black screen, boot from your backup and restore the original `boot-args`.

### Battery, EC and standby

- **SSDT-BAT0** reads the embedded controller in bytes and rechecks unusually low capacity readings while on AC power.
- **SSDT-HWEC-QUIET** rate-limits `_QA0`, avoids waiting for the EC lock and notifies AC0 when the power source changes. Both source files are under `Patches/ACPI/`. The compiled tables are already in the EFI.
- **S0ixStandby 0.10.5** runs with DeepIdleInputWake 1.1.1 and SSDT-DEEPIDLE. PC10 measures CPU package residency. Platform S0i3 and display DC9 remain unverified here.

## Audio fixes

### Internal microphone

- The EFI adds `TGLDmic.kext` 0.9.4 (last entry under Kernel → Add) and `-tgldmic` at the end of `boot-args`. The driver is the unmodified v0.9.4 build from [adjirade/IntelSST-DMIC](https://github.com/adjirade/IntelSST-DMIC).
- Install the matching HAL plug-in `TGLDmic-0.9.4.pkg` separately (not included in this ZIP), reboot, and choose `Internal Microphone (TGLDmic)` as the input. Voice input worked in a WeChat call.

### 3.5 mm headphone output

- The previous `NodesToPatch` disabled `DAC 16` and defined `NID 22` as a speaker, so a four-pole headset stayed silent. The new `VoodooHDA_BL.kext` keeps `DAC 16` enabled and polls `PIN_SENSE(0x16)` every 400 ms: on plug it sets `GPIO1 data=0` and `EAPD(0x17)=0` for the headphone path; on unplug it restores `GPIO1 data=2` and `EAPD=2` for the speakers.
- A four-pole headset switched output to the headphones on plug and back to the speakers on unplug. Rebooting with and without the headset connected produced no screech.

## USB mapping

- `Kernel → Add` pairs `USBToolBox.kext` 1.2.0 with `UTBMap.kext`; the earlier public package shipped the placeholder `UTBDefault.kext`, which carries no port table. The map is injected into two controllers:
  - XHCI `8086:51ED`: 8 ports, `port-count = 0x0F`. HS01 and HS02 are USB-A, HS03 and HS04 are USB-C, HS07 is the internal camera, HS10 is the internal Bluetooth radio, and SS01 and SS03 are USB-A 3.0.
  - Thunderbolt controller `8086:A71E`: 2 ports, `port-count = 0x04`. SS01 and SS03 are USB-C 3.0.
- The camera and Bluetooth ports are marked internal (255); the rest are marked USB-A (3) or USB-C (9) to match the physical connectors.
- On the test machine, `ioreg` after boot showed a `ports` property identical to `UTBMap.kext` for both controllers, with all 10 ports enumerated; the internal camera and Bluetooth worked under this map.

## Package layout

```text
MateBook16s-2023-i5-13500H-EFI-public/
├── EFI/
│   ├── BOOT/            UEFI boot entry
│   └── OC/              config.plist, ACPI, Drivers, Kexts, Resources
├── Patches/ACPI/        SSDT-BAT0.dsl, SSDT-HWEC-QUIET.dsl
├── README_CN.md         简体中文
└── README.md            English
```

## Credits

[guojunwh's MateBook 16s i9 project](https://github.com/guojunwh/Huawei-MateBook-16s-2023-Hackintosh) provided platform and documentation references. The results above come from the i5 machine.

[Acidanthera](https://github.com/acidanthera) · [WhateverXe](https://github.com/brandonedley/WhateverXe) · [S0ixStandby](https://github.com/labrouss/S0ixStandby) · [VoodooHDA](https://github.com/CloverHackyColor/VoodooHDA) · [TGLDmic](https://github.com/adjirade/IntelSST-DMIC) · [VoodooI2C](https://github.com/VoodooI2C) · [OpenIntelWireless](https://github.com/OpenIntelWireless) · [USBToolBox](https://github.com/USBToolBox)

Drivers and utilities retain their upstream licenses. Results apply to the tested hardware and OS build.
