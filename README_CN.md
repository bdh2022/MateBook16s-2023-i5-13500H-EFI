# 华为 MateBook 16s 2023 · i5-13500H 黑苹果 EFI

**简体中文** · [English](README.md)　|　[下载 EFI](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/download/efi-2027-01-01-c/MateBook16s-2023-i5-13500H-EFI-public.zip) · [校验文件](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/download/efi-2027-01-01-c/SHA256SUMS.txt) · [历史版本](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases)

**macOS Tahoe 26.7.5**　·　**OpenCore 1.0.9**　·　**Intel Iris Xe**　·　**MacBookPro16,2**

在 32 GB 的 i5 版 MateBook 16s 上完成两轮音频测试。内置双麦可采集双声道音频，3.5 mm 耳机支持播放中自动切换。测试结果见[音频修复](#音频修复)。

> [!IMPORTANT]
> **2027-01-01 · C 版**　内置双麦使用按需启动的 M1 驱动，耳机使用响应插孔事件的 E1 驱动。保留定制 USB 映射、ACPI 和睡眠组件。升级时请使用本版配套的两个驱动。已安装 0.9.4 HAL 插件的用户可继续使用。

[硬件配置](#硬件配置) · [功能状态](#功能状态) · [快速上手](#快速上手) · [顶排快捷键](#顶排快捷键) · [启动与电源管理](#启动与电源管理) · [音频修复](#音频修复) · [USB 定制](#usb-定制) · [文件结构](#文件结构)

## 硬件配置

| 部件 | 测试机规格 | 驱动与配置 |
| --- | --- | --- |
| 处理器 | Core i5-13500H，4P + 8E，12 核 16 线程 | XCPM、SSDT-PLUG-ALT，关闭 CpuTopologyRebuild |
| 核显 | Intel Iris Xe · `8086:A7A0` | WhateverXe 0.8.6，系统另装 WhateverXe Graphics 0.4.5 |
| 存储 | WD PC SN740 NVMe | NVMeFix 1.1.4 |
| 无线与蓝牙 | Intel CNVi · `8086:51F1` | ForbiddenItlwm 0.5.4、IntelBluetoothFirmware、IntelBTPatcher、BlueToolFixup |
| 音频 | Intel cAVS/HDA · `8086:51CA` | VoodooHDA_BL 3.7.1 (E1)，SN6140 插孔自动切换 |
| 内置双麦 | Intel SST DMIC · `8086:AE20` | TGLDmic 0.9.4 (M1)，EFI 内置 kext，系统另装 HAL 插件 |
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
| 合盖睡眠与唤醒 | 🟡 短测通过 | 插电和电池下均可唤醒并再次录放。电池复测有两次中途唤醒，随后自动入睡 |
| USB 接口 | ✅ 可用 | USBToolBox + UTBMap 定制：XHCI 8 口、Thunderbolt 2 口，含内置摄像头与蓝牙 |
| 启动与内屏点亮 | 🟡 观察中 | 偶有系统盘等待，另一次电池补丁试验中出现黑屏，已回退该补丁 |
| 3.5 mm 耳机输出 | ✅ 可用 | 连续播放时实测耳机 → 扬声器 → 耳机，插入后外放静音 |
| 内置数字双麦 | ✅ 双声道采集 | M1 配合 0.9.4 HAL，48 kHz，讲话时两路电平均上升 |

## 快速上手

1. **下载并校验。** 在 [Release 附件](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/tag/efi-2027-01-01-c) 下载 `MateBook16s-2023-i5-13500H-EFI-public.zip` 和 `SHA256SUMS.txt`。GitHub 自动生成的 **Source code** 仅含仓库文档和校验文件。在下载目录运行下方命令，确认结果为 `OK`。
2. **填写机器身份。** 解压后打开 `EFI/OC/config.plist`，在 `PlatformInfo → Generic` 填写自己的 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 6 字节的 `ROM`。公开包已清空或归零这四项。可用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成对应机型信息。不要公开填写后的配置。
3. **先用 U 盘试启动。** 保留原盘 EFI 和 Windows 的 `EFI/Microsoft`。确认 U 盘 EFI 分区根目录下有 `EFI/BOOT/BOOTx64.efi` 与 `EFI/OC/config.plist`。先验证内屏、键盘、磁盘、声音和睡眠，再决定是否迁移到内置盘。
4. **核对系统组件。** 测试机另装了 [WhateverXe Graphics 0.4.5](https://github.com/b00t0x/WhateverXe-Graphics/releases)，压缩包不含该安装器。请按系统版本核对上游兼容性。配置使用 `-allow3d`、AMFIAnchor、`SecureBootModel=Disabled` 和非默认的 `csr-active-config`。部署前请检查这些安全相关设置。
5. **安装双麦 HAL 插件。** 若尚未安装，请从 [TGLDmic v0.9.4](https://github.com/adjirade/IntelSST-DMIC/releases/tag/v0.9.4) 获取配套 HAL 插件。保留本 EFI 中的 M1 内核驱动，避免同时启用 `OhMyDSP.driver`。重启后在「系统设置 → 声音 → 输入」选择 `Internal Microphone (TGLDmic)`。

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

### 内置双麦与耳机

- **M1 双麦** 基于 [IntelSST-DMIC 0.9.4](https://github.com/adjirade/IntelSST-DMIC/tree/v0.9.4)。EFI 已启用 `TGLDmic.kext` 和 `-tgldmic`。打开输入时启动 DSP，最后一个录音客户端退出或系统进入睡眠时停止采集。唤醒后等应用再次请求输入。系统侧需要单独安装 HAL 插件。
- **E1 耳机** 基于 VoodooHDA_BL 3.7.1，启用 SN6140 的 DAC 16。首次播放时注册插孔事件，插拔时读取 `PIN_SENSE(0x16)` 并切换 GPIO1 和 EAPD。唤醒后首次播放会重新注册事件。系统输出名称可能一直显示 `Speaker (Analog)`。
- 两个驱动沿用上游版本号。可在终端运行下方命令确认 `MBMicBuild=M1`、`MBSleepGuard=Yes` 和 `MBJackBuild=E1`。结束所有录音后，`MBMicState` 应回到 `idle`。

### 两轮实机结果

每次采集 8 秒，比较前 3 秒安静段和后 5 秒讲话段。下表为讲话时左、右声道相对安静段的电平增幅，受音量和环境影响。

| 测试场景 | 第一轮（左 / 右） | 第二轮（左 / 右） |
| --- | --- | --- |
| 单独采集双麦 | +32.2 / +32.5 dB | +26.1 / +26.2 dB |
| 耳机播放并采集 | +28.6 / +28.9 dB | +10.5 / +11.5 dB |
| 电池合盖唤醒后录放 | +25.1 / +24.8 dB | +14.1 / +13.0 dB |
| 插电合盖唤醒后录放 | +33.1 / +33.8 dB | 未复测 |

5 次同时录放中，每次都观测到 7.8–7.9 秒的重叠，耳机双侧有声，扬声器静音。采集结束后驱动恢复空闲，日志确认 DSP 核心 0 断电。第二轮电池合盖期间，两次中途唤醒均伴随蓝牙输入活动，之后系统自行重新入睡，双麦采集次数未增加。

本次确认了两个输入声道都有响应。尚未逐颗隔离拾音器，也未验证 C 版整夜睡眠或长时间通话。

```sh
ioreg -r -c TGLDmic -l -w0 | grep -E 'MBMicBuild|MBSleepGuard|MBMicState'
ioreg -r -c VoodooHDADevice -l -w0 | grep -E 'MBJackBuild|MBJackRoute'
```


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
├── Patches/Audio/       E1、M1 补丁、构建说明与许可
├── Patches/ACPI/        SSDT-BAT0.dsl、SSDT-HWEC-QUIET.dsl
├── README_CN.md         中文说明
└── README.md            English
```

## 致谢与上游项目

感谢 [guojunwh 的 MateBook 16s i9 项目](https://github.com/guojunwh/Huawei-MateBook-16s-2023-Hackintosh) 提供机型适配与文档结构参考。本文状态和计时取自 i5 测试机。

[Acidanthera](https://github.com/acidanthera) · [WhateverXe](https://github.com/brandonedley/WhateverXe) · [S0ixStandby](https://github.com/labrouss/S0ixStandby) · [VoodooHDA](https://github.com/CloverHackyColor/VoodooHDA) · [TGLDmic](https://github.com/adjirade/IntelSST-DMIC) · [VoodooI2C](https://github.com/VoodooI2C) · [OpenIntelWireless](https://github.com/OpenIntelWireless) · [USBToolBox](https://github.com/USBToolBox)

各驱动与工具遵循对应上游许可。测试结果仅适用于上述机器和系统组合。
