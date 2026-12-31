# 华为 MateBook 16s 2023 · i5-13500H 黑苹果 EFI

**简体中文** · [English](README.md)　|　[下载 EFI](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/download/efi-2026-12-31-usb/MateBook16s-2023-i5-13500H-EFI-public.zip) · [校验文件](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/download/efi-2026-12-31-usb/SHA256SUMS.txt) · [历史版本](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases)

**macOS Tahoe 26.7.5**　·　**OpenCore 1.0.9**　·　**Intel Iris Xe**　·　**MacBookPro16,2**

这套 EFI 在一台 32 GB 的 i5 版 MateBook 16s 上实测。内外屏、Metal、扬声器、内置双麦、3.5 mm 耳机输出、USB 端口、无线网络和合盖唤醒可用。

> [!IMPORTANT]
> **2026-12-31 USB 定制版**在 12 月 30 日版基础上新增 `TGLDmic.kext` 0.9.4 和启动参数 `-tgldmic`，将 `VoodooHDA_BL.kext` 换成 SN6140 插孔自动切换版，并以定制端口映射 `UTBMap.kext` 替代占位的 `UTBDefault.kext`。其余 EFI 文件未改动。首次使用请先备份，填入自己的 SMBIOS 信息，并保留可独立启动的恢复介质。

[硬件配置](#硬件配置) · [功能状态](#功能状态) · [快速上手](#快速上手) · [顶排快捷键](#顶排快捷键) · [启动与电源管理](#启动与电源管理) · [音频修复](#音频修复) · [USB 定制](#usb-定制) · [文件结构](#文件结构)

## 硬件配置

| 部件 | 测试机规格 | 驱动与配置 |
| --- | --- | --- |
| 处理器 | Core i5-13500H，4P + 8E，12 核 16 线程 | XCPM、SSDT-PLUG-ALT，关闭 CpuTopologyRebuild |
| 核显 | Intel Iris Xe · `8086:A7A0` | WhateverXe 0.8.6，系统另装 WhateverXe Graphics 0.4.5 |
| 存储 | WD PC SN740 NVMe | NVMeFix 1.1.4 |
| 无线与蓝牙 | Intel CNVi · `8086:51F1` | ForbiddenItlwm 0.5.4、IntelBluetoothFirmware、IntelBTPatcher、BlueToolFixup |
| 音频 | Intel cAVS/HDA · `8086:51CA` | VoodooHDA_BL 3.7.1，SN6140 插孔自动切换 |
| 内置双麦 | Intel SST DMIC · `8086:AE20` | TGLDmic 0.9.4，EFI 内置 kext，系统另装 HAL 插件 |
| USB | Intel XHCI · `8086:51ED`、Thunderbolt · `8086:A71E` | USBToolBox 1.2.0 + UTBMap，10 个端口 |
| 键盘与触控 | PS/2 键盘、I²C 触控板与触摸屏 | VoodooPS2Controller、VoodooI2C、VoodooI2CHID |
| 引导与系统 | OpenCore 1.0.9，GoldenGate 图形菜单 | MacBookPro16,2 · Tahoe 26.7.5（25G450） |

## 功能状态

| 功能 | 状态 | 实测与限制 |
| --- | :---: | --- |
| 核显加速、亮度、外接显示器 | ✅ 可用 | 系统报告支持 Metal，需配套图形组件 |
| CPU 变频 | ✅ 可用 | 16 个逻辑处理器均有活动，系统可能显示 16 核 16 线程 |
| Wi-Fi、蓝牙 | ✅ 可用 | 测试机为 Intel 无线方案 |
| 键盘、触控板、触摸屏 | ✅ 可用 | 自定义热键需额外绑定 |
| 电池电量与充电状态 | ✅ 可用 | 接电时复核异常低电量，减少重复通知 |
| 内置扬声器、耳麦麦克风 | ✅ 可用 | 3.5 mm 耳麦的输入、输出分别验证 |
| 合盖睡眠与唤醒 | 🟡 有限制 | 三次 PC10 驻留率均为 99%，唤醒约 2.9–14.7 秒 |
| USB 接口 | ✅ 可用 | USBToolBox + UTBMap 定制：XHCI 8 口、Thunderbolt 2 口，含内置摄像头与蓝牙 |
| 启动与内屏点亮 | 🟡 观察中 | 偶有系统盘等待，另一次电池补丁试验中出现黑屏，已回退该补丁 |
| 3.5 mm 耳机输出 | ✅ 可用 | 四段式耳机插入后自动切到耳机，拔出回到扬声器 |
| 内置数字双麦 | ✅ 可用 | TGLDmic 0.9.4，需安装 HAL 插件并在声音设置中选用 |

## 快速上手

1. **下载并校验。** 在 [Release 附件](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/tag/efi-2026-12-31-usb) 下载 `MateBook16s-2023-i5-13500H-EFI-public.zip` 和 `SHA256SUMS.txt`。GitHub 自动生成的 **Source code** 仅含仓库文档和校验文件。在下载目录运行下方命令，确认结果为 `OK`。
2. **填写机器身份。** 解压后打开 `EFI/OC/config.plist`，在 `PlatformInfo → Generic` 填写自己的 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 6 字节的 `ROM`。公开包已清空或归零这四项。可用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成对应机型信息。不要公开填写后的配置。
3. **先用 U 盘试启动。** 保留原盘 EFI 和 Windows 的 `EFI/Microsoft`。确认 U 盘 EFI 分区根目录下有 `EFI/BOOT/BOOTx64.efi` 与 `EFI/OC/config.plist`。先验证内屏、键盘、磁盘、声音和睡眠，再决定是否迁移到内置盘。
4. **核对系统组件。** 测试机另装了 [WhateverXe Graphics 0.4.5](https://github.com/b00t0x/WhateverXe-Graphics/releases)，压缩包不含该安装器。请按系统版本核对上游兼容性。配置使用 `-allow3d`、AMFIAnchor、`SecureBootModel=Disabled` 和非默认的 `csr-active-config`。部署前请检查这些安全相关设置。
5. **安装双麦 HAL 插件。** 从 [TGLDmic v0.9.4](https://github.com/adjirade/IntelSST-DMIC/releases/tag/v0.9.4) 下载 `TGLDmic-0.9.4.pkg` 并安装，重启后在「系统设置 → 声音 → 输入」选择 `Internal Microphone (TGLDmic)`。HAL 目录中若已有 `OhMyDSP.driver`，请先备份移走，两者不能同时启用。不装插件时内置双麦不会出现，其余功能不受影响。

```sh
shasum -a 256 -c SHA256SUMS.txt
```

## 顶排快捷键

在 macOS 的「键盘 → 键盘快捷键 → 功能键」中开启「将 F1、F2 等键用作标准功能键」，再用 Fn 灯区分两种模式。灯亮时使用标准功能键，灯灭时按机身图标触发。不同固件可先用快捷键录入框核对键值。

| 物理按键 | 图标模式 | 需要手动设置的操作 |
| --- | --- | --- |
| F1 / F2、F3、F4–F6 | 亮度、键盘背光、音量 | 背光由 EC 控制 |
| F7 | F17 | 绑定当前输入设备的静音操作 |
| F8 / F10 / F11 | F18 / F19 / F13 | 可分配调度中心、启动应用或截屏 |
| F9 | F16 | 在「快捷指令」创建「切换无线局域网」，添加键盘快捷键时按 F9 |

EFI 提供按键映射。测试机用于执行快捷操作的本地程序和用户偏好设置不在包内。

## 启动与电源管理

### 内屏初始化

测试机使用 `gfxrst=1` 和 `Resolution=Max`。下面是接电状态的一组对照，未计入 BIOS 和 OpenCore。各行起止点不同，不能相加。

| 计时区间 | 修改前 | 加入 `gfxrst=1` 后 |
| --- | ---: | ---: |
| 内核启动 → 系统卷就绪 | 2.32 秒 | 2.26 秒 |
| WindowServer 登记核显 → 首次内屏设屏完成 | 10.59 秒 | 2.59 秒 |
| 内核启动 → 桌面就绪 | 26.09 秒 | 16.90 秒 |

后续恢复本版电池表后，接电和电池启动到桌面分别为 17.85 秒、18.20 秒。登录时间会影响结果。若修改显示参数后黑屏，请用备份启动，恢复原有 `boot-args`。

### 电池、EC 与待机

- **SSDT-BAT0** 以字节方式读取 EC，接电且容量异常偏低时交叉检查并复读。保留实测可用的版本。
- **SSDT-HWEC-QUIET** 对 `_QA0` 限频，非阻塞获取 EC 锁，检测到供电变化时通知 AC0。两份源码都在压缩包的 `Patches/ACPI/` 中，正常使用无需重新编译。
- **S0ixStandby 0.10.5** 搭配 DeepIdleInputWake 1.1.1 和 SSDT-DEEPIDLE。PC10 数据只表示 CPU 封装低功耗驻留率，整机 S0i3 和显示 DC9 暂未独立验证。

## 音频修复

### 内置双麦

- EFI 新增 `TGLDmic.kext` 0.9.4（`Kernel → Add` 末项），并在 `boot-args` 末尾加 `-tgldmic`。驱动为 [adjirade/IntelSST-DMIC](https://github.com/adjirade/IntelSST-DMIC) 的 v0.9.4 原件。
- 系统侧需另装同版本 HAL 插件 `TGLDmic-0.9.4.pkg`（本包未附带），安装后重启，输入设备选 `Internal Microphone (TGLDmic)`。实测微信语音输入正常。

### 3.5 mm 耳机输出

- 旧版 `NodesToPatch` 禁用了 `DAC 16`，并把 `NID 22` 定义为扬声器，四段式耳机插入后没有输出。新版 `VoodooHDA_BL.kext` 保持 `DAC 16` 启用，每 400 ms 轮询 `PIN_SENSE(0x16)`：插入时 `GPIO1 data=0`、`EAPD(0x17)=0`，切到耳机通路；拔出时 `GPIO1 data=2`、`EAPD=2`，回到扬声器。
- 实测四段式耳机插入后自动切到耳机输出，拔出回到扬声器；插着耳机与不插耳机各重启一次均无啸叫。

## USB 定制

- `Kernel → Add` 用 `USBToolBox.kext` 1.2.0 搭配 `UTBMap.kext`（原公开包为占位的 `UTBDefault.kext`，不含端口表）。映射由内核扩展注入到两组控制器：
  - XHCI `8086:51ED`：8 口，`port-count = 0x0F`。HS01、HS02 为 USB-A，HS03、HS04 为 USB-C，HS07 为内置摄像头，HS10 为内置蓝牙，SS01、SS03 为 USB-A 3.0。
  - Thunderbolt 控制器 `8086:A71E`：2 口，`port-count = 0x04`。SS01、SS03 为 USB-C 3.0。
- 摄像头与蓝牙标为内建（255），其余按物理接口标为 USB-A（3）或 USB-C（9）。
- 实测启动后 `ioreg` 中两组控制器的 `ports` 与 `UTBMap.kext` 完全一致，10 个端口均已枚举；内置摄像头与蓝牙在此映射下正常工作。

## 文件结构

```text
MateBook16s-2023-i5-13500H-EFI-public/
├── EFI/
│   ├── BOOT/            启动入口
│   └── OC/              config.plist、ACPI、Drivers、Kexts、Resources
├── Patches/ACPI/        SSDT-BAT0.dsl、SSDT-HWEC-QUIET.dsl
├── README_CN.md         中文说明
└── README.md            English
```

## 致谢与上游项目

感谢 [guojunwh 的 MateBook 16s i9 项目](https://github.com/guojunwh/Huawei-MateBook-16s-2023-Hackintosh) 提供机型适配与文档结构参考。本文状态和计时取自 i5 测试机。

[Acidanthera](https://github.com/acidanthera) · [WhateverXe](https://github.com/brandonedley/WhateverXe) · [S0ixStandby](https://github.com/labrouss/S0ixStandby) · [VoodooHDA](https://github.com/CloverHackyColor/VoodooHDA) · [TGLDmic](https://github.com/adjirade/IntelSST-DMIC) · [VoodooI2C](https://github.com/VoodooI2C) · [OpenIntelWireless](https://github.com/OpenIntelWireless) · [USBToolBox](https://github.com/USBToolBox)

各驱动与工具遵循对应上游许可。测试结果仅适用于上述机器和系统组合。
