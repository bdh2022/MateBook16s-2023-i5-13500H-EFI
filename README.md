# Huawei MateBook 16s 2023 · Core i5-13500H Hackintosh EFI

**[简体中文 · 安装与实测](README_CN.md)** · English　|　**[下载 EFI / Download ZIP](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/download/efi-2027-01-01-c/MateBook16s-2023-i5-13500H-EFI-public.zip)** · [SHA-256](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/download/efi-2027-01-01-c/SHA256SUMS.txt) · [Releases](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases)

**macOS Tahoe 26.7.5**　·　**OpenCore 1.0.9**　·　**Intel Iris Xe**　·　**MacBookPro16,2**

**中文速览**　C 版已在 i5 实机上完成双声道拾音、耳机插拔、同时录放及合盖唤醒测试。[查看中文指南](README_CN.md)

> [!IMPORTANT]
> **2027-01-01 · Build C** pairs the on-demand M1 microphone driver with the event-driven E1 headphone driver. The custom USB map, ACPI tables and sleep components are unchanged. Use both drivers from this package together. An existing 0.9.4 HAL installation can stay in place.

[Hardware](#hardware) · [Compatibility](#compatibility) · [Quick start](#quick-start) · [Function keys](#function-keys) · [Boot and power management](#boot-and-power-management) · [Audio fixes](#audio-fixes) · [USB mapping](#usb-mapping) · [Package layout](#package-layout)

## Hardware

| Component | Tested hardware | Driver or configuration |
| --- | --- | --- |
| CPU | Intel Core i5-13500H · 4P + 8E · 12 cores, 16 threads | XCPM, SSDT-PLUG-ALT, CpuTopologyRebuild disabled |
| Graphics | Intel Iris Xe · `8086:A7A0` | WhateverXe 0.8.6 and a separate WhateverXe Graphics 0.4.5 installation |
| Memory and storage | 32 GB · WD PC SN740 NVMe | NVMeFix 1.1.4 |
| Wireless | Intel CNVi · `8086:51F1` | ForbiddenItlwm 0.5.4, IntelBluetoothFirmware, IntelBTPatcher, BlueToolFixup |
| Audio | Intel cAVS/HDA · `8086:51CA` | VoodooHDA_BL 3.7.1 (E1) with SN6140 jack auto-switch |
| Microphone array | Intel SST DMIC · `8086:AE20` | TGLDmic 0.9.4 (M1) in the EFI, plus the HAL plug-in |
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
| Lid sleep and wake | 🟡 Short tests passed | Audio resumed on AC and battery. Two interim wakes on battery were followed by automatic sleep |
| USB | ✅ Working | Custom USBToolBox + UTBMap: 8 XHCI ports and 2 Thunderbolt ports, including the internal camera and Bluetooth |
| Startup and display | 🟡 Monitoring | Occasional root-device delay. One black screen during a separate battery patch trial. That patch was reverted |
| 3.5 mm headphones | ✅ Working | Headphones → speakers → headphones during playback. The speakers muted on insertion |
| Internal digital microphones | ✅ Two-channel capture | M1 with the 0.9.4 HAL. Both input levels rose during speech at 48 kHz |

## Quick start

1. **Download the [release assets](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/tag/efi-2027-01-01-c).** Save `MateBook16s-2023-i5-13500H-EFI-public.zip` and `SHA256SUMS.txt` together. GitHub's automatic **Source code** downloads contain only repository documentation and checksums. Run the command below in the download directory and look for `OK`.
2. **Set up SMBIOS.** Open `EFI/OC/config.plist` and supply unique `SystemSerialNumber`, `MLB`, `SystemUUID` and six-byte `ROM` values under `PlatformInfo → Generic`. All four have been cleared. [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) can generate identifiers for MacBookPro16,2. Keep the personalized configuration private.
3. **Test from USB first.** Back up the original EFI and preserve `EFI/Microsoft` on dual-boot systems. Verify that the USB EFI partition contains `EFI/BOOT/BOOTx64.efi` and `EFI/OC/config.plist`. Test the display, input devices, storage, sound and sleep before changing the internal disk.
4. **Check system requirements.** The test machine also runs [WhateverXe Graphics 0.4.5](https://github.com/b00t0x/WhateverXe-Graphics/releases), installed separately. Check upstream OS compatibility. Review the security settings before adopting this configuration, including `-allow3d`, AMFIAnchor, `SecureBootModel=Disabled` and a non-default `csr-active-config`.
5. **Install the microphone HAL plug-in** from [TGLDmic v0.9.4](https://github.com/adjirade/IntelSST-DMIC/releases/tag/v0.9.4) if needed. Keep the M1 kernel driver from this EFI. Avoid running `OhMyDSP.driver` alongside it. Reboot and select `Internal Microphone (TGLDmic)` in System Settings → Sound → Input.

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

### Microphones and headphones

- **M1** is a custom build of [IntelSST-DMIC 0.9.4](https://github.com/adjirade/IntelSST-DMIC/tree/v0.9.4). The EFI enables `TGLDmic.kext` and `-tgldmic`. Opening the input starts the DSP. Capture stops when the last client closes or the system goes to sleep. After wake, the driver waits for a new input request. Install the HAL plug-in separately.
- **E1** enables DAC 16 on the SN6140. This VoodooHDA_BL 3.7.1 build registers jack events on first playback, reads `PIN_SENSE(0x16)` on insertion and removal, and switches GPIO1 and EAPD. Playback re-arms events after wake. macOS may keep showing `Speaker (Analog)` for both routes.
- Both drivers retain their upstream version numbers. Use the commands below to check for `MBMicBuild=M1`, `MBSleepGuard=Yes` and `MBJackBuild=E1`. After all capture clients close, `MBMicState` should return to `idle`.

### Two rounds of hardware tests

Each eight-second measurement compared five seconds of speech with three seconds of initial quiet. Values show the level increase on the left and right channels. Speech volume and background noise varied.

| Test | Round 1 (L / R) | Round 2 (L / R) |
| --- | --- | --- |
| Microphone only | +32.2 / +32.5 dB | +26.1 / +26.2 dB |
| Capture during headphone playback | +28.6 / +28.9 dB | +10.5 / +11.5 dB |
| Same test after wake on battery | +25.1 / +24.8 dB | +14.1 / +13.0 dB |
| Same test after wake on AC | +33.1 / +33.8 dB | Not repeated |

All five simultaneous playback and capture tests showed 7.8–7.9 seconds of overlap. Both earpieces played with the speakers muted. The driver returned to idle and logged DSP core 0 power-down. In the second battery test, Bluetooth input activity coincided with two interim wakes. The laptop returned to sleep after each, with no new microphone streams.

Both input channels responded. Individual microphone elements were not isolated. Overnight sleep and long calls remain untested on build C.

```sh
ioreg -r -c TGLDmic -l -w0 | grep -E 'MBMicBuild|MBSleepGuard|MBMicState'
ioreg -r -c VoodooHDADevice -l -w0 | grep -E 'MBJackBuild|MBJackRoute'
```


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
├── Patches/Audio/       E1 and M1 patches, build notes and licenses
├── Patches/ACPI/        SSDT-BAT0.dsl, SSDT-HWEC-QUIET.dsl
├── README_CN.md         简体中文
└── README.md            English
```

## Credits

[guojunwh's MateBook 16s i9 project](https://github.com/guojunwh/Huawei-MateBook-16s-2023-Hackintosh) provided platform and documentation references. The results above come from the i5 machine.

[Acidanthera](https://github.com/acidanthera) · [WhateverXe](https://github.com/brandonedley/WhateverXe) · [S0ixStandby](https://github.com/labrouss/S0ixStandby) · [VoodooHDA](https://github.com/CloverHackyColor/VoodooHDA) · [TGLDmic](https://github.com/adjirade/IntelSST-DMIC) · [VoodooI2C](https://github.com/VoodooI2C) · [OpenIntelWireless](https://github.com/OpenIntelWireless) · [USBToolBox](https://github.com/USBToolBox)

Drivers and utilities retain their upstream licenses. Results apply to the tested hardware and OS build.
