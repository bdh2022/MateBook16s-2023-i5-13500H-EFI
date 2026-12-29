# 华为 MateBook 16s 2023（i5-13500H）Hackintosh EFI

[下载公开版 EFI](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/tag/efi-2026-12-29) · [English](README.md) · [校验文件](SHA256SUMS.txt)

适用于华为 MateBook 16s 2023 款，搭载 Intel Core i5-13500H 和 Iris Xe 核显。以下结果来自一台实机。BIOS、硬件批次和 macOS 版本都可能影响兼容性。

**首次使用前请备份原 EFI，准备好恢复方式，并填入自己的 SMBIOS 信息。** 公开包已清空设备标识，不能直接使用。

## 2026 年 12 月 29 日更新

### 缩短内屏初始化时间

这台机器在打开内屏显示接口时，启动画面复制曾持续约 8 秒。在 WhateverXe 0.8.6 下加入 `gfxrst=1`，改用重置方式初始化启动画面，保留 OpenCore 的 `Resolution=Max`。复测时系统仍报告支持 Metal。

| macOS Tahoe 26.7.5，外接电源 | 修改前 | 加入 `gfxrst=1` 后 |
|---|---:|---:|
| 系统卷就绪 | 2.32 秒 | 2.26 秒 |
| WindowServer 登记核显至内屏首次设屏完成 | 10.59 秒 | 2.59 秒 |
| 内核启动至桌面就绪 | 26.09 秒 | 16.90 秒 |

这组对照只改了 `gfxrst=1`，修改后测了一次。核显初始化缩短约 8 秒。首行和末行从内核启动计时，均不含 BIOS 和 OpenCore，各行不能相加。登录过程会影响桌面时间。此前偶发的系统卷查找前延迟仍需观察。

### 已有可用 EFI 时，只试启动优化

1. 备份 `EFI/OC/config.plist`，保留能正常启动的 EFI。
2. 找到 `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`。保留原参数，在末尾加一个空格和 `gfxrst=1`。已有 `gfxrst=` 时只修改它的值。
3. 保存后重启，检查内屏、外接显示器和唤醒。启动画面切换可能有变化。若出现异常，恢复原参数或用备份启动。

### 本版其他改动

- 启用 `SMCLightSensor.kext`。复测的开机首分钟内未再出现此前的环境光传感器报错。
- 同步实机的 `SSDT-BAT0.aml` 与 `SSDT-HWEC-QUIET.aml`。接电时对异常低电量读数做复核，电源状态发生变化时通知系统，减少重复通知。
- 将启动文件放回 `EFI/BOOT/BOOTx64.efi`，与实机目录一致。OpenCore 和 kext 二进制文件未更换。

## 实机测试情况

- macOS Tahoe 26 已安装并能进入桌面。
- Intel Iris Xe 显示、外接显示器、扬声器、Wi-Fi、蓝牙、电池显示、屏幕亮度、触控板、触摸屏和 USB 接口已报告正常。
- 启用 S0ixStandby、DeepIdleInputWake 与 SSDT-DEEPIDLE 后，合盖睡眠可以唤醒。
- 三次测试的 PC10 驻留率均为 99%。记录到的唤醒时间约为 2.9 至 14.7 秒，睡眠时间较长时唤醒有时会变慢。
- 有线耳机麦克风输入可用，但 3.5 mm 耳机音频输出未被系统识别。
- 内置 Intel SST 数字麦克风目前不可用。

以上是单台设备上的实测反馈，不代表其他机器可以获得相同结果。睡眠唤醒和 PC10 结果也不等于所有低功耗指标都已验证。

## 公开版隐私处理

公开版在 `EFI/OC/config.plist` 中清空或归零了以下 SMBIOS 字段。

- `PlatformInfo -> Generic -> SystemSerialNumber`
- `PlatformInfo -> Generic -> MLB`
- `PlatformInfo -> Generic -> SystemUUID`
- `PlatformInfo -> Generic -> ROM`

可使用 GenSMBIOS 为自己的设备生成独立信息，填入对应字段。保留你现有的有效机型信息，切勿公开或借用他人的序列号。

本公开包不包含 `EFI/Microsoft`，不含 Windows Boot Manager，也不包含原始机器专属配置备份。

## 配置概览

- OpenCore 图形启动菜单使用 GoldenGate 主题。
- CPU 身份仿冒配置为 Ice Lake，这是本机测试配置的一部分，不表示真实 CPU 变为 Ice Lake。
- S0ixStandby 与 DeepIdleInputWake 已启用。
- `SSDT-DEEPIDLE.aml` 已启用。
- CpuTopologyRebuild 已保留在 EFI 中，但未启用。
- 启动跑码和 OpenCore 调试输出已关闭。

## 下载与校验

在 [本版发布页](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases/tag/efi-2026-12-29) 的 **Assets** 中下载 `MateBook16s-2023-i5-13500H-EFI-public.zip` 和 `SHA256SUMS.txt`。GitHub 自动生成的 Source code 压缩包只含仓库文档。将两个下载文件放在同一目录，在该目录运行以下命令，确认输出包含 `OK`。

```sh
shasum -a 256 -c SHA256SUMS.txt
```

解压后检查 `EFI/BOOT/BOOTx64.efi` 和 `EFI/OC/config.plist`。双系统用户请保留自己的 `EFI/Microsoft` 目录。旧版可从 [历史发布](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases) 下载。

## 参考项目

- [华为 MateBook 16s 2023 Hackintosh 项目](https://github.com/guojunwh/Huawei-MateBook-16s-2023-Hackintosh)
- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [WhateverXe](https://github.com/brandonedley/WhateverXe)
- [VirtualSMC](https://github.com/acidanthera/VirtualSMC)
- [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)

各驱动和工具仍受其各自上游许可约束。分发或修改二进制文件前，请检查并遵守相应许可证。本仓库用于学习和个人测试，不构成硬件兼容性保证。
