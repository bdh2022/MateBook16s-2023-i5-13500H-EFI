# 华为 MateBook 16s 2023（i5-13500H）Hackintosh EFI

这是基于一台 MateBook 16s 2023、Intel Core i5-13500H 实机配置整理的公开参考 EFI。该配置基于用户实际测试结果，非官方支持方案。不同 BIOS、硬件批次和 macOS 版本的表现可能不同。

## 实机测试情况

- macOS Tahoe 26 已安装并能进入桌面。
- Intel Iris Xe 显示、外接显示器、扬声器、Wi-Fi、蓝牙、电池显示、屏幕亮度、触控板、触摸屏和 USB 接口已报告正常。
- 启用 S0ixStandby、DeepIdleInputWake 与 SSDT-DEEPIDLE 后，合盖睡眠可以唤醒。
- 三次测试的 PC10 驻留率均为 99%。记录到的唤醒时间约为 2.9 至 14.7 秒，睡眠时间较长时唤醒有时会变慢。
- 有线耳机麦克风输入可用，但 3.5 mm 耳机音频输出未被系统识别。
- 内置 Intel SST 数字麦克风目前不可用。

以上是单台设备上的实测反馈，不代表其他机器可以获得相同结果。睡眠唤醒和 PC10 结果也不等于所有低功耗指标都已验证。

## 公开版隐私处理

公开版 `EFI/OC/config.plist` 中以下 SMBIOS 专属值已清空或归零：

- `PlatformInfo -> Generic -> SystemSerialNumber`
- `PlatformInfo -> Generic -> MLB`
- `PlatformInfo -> Generic -> SystemUUID`
- `PlatformInfo -> Generic -> ROM`

**此公开配置不可直接启动。** 使用前请为自己的设备生成独立 SMBIOS 值并填入上述字段。不要复制他人的序列号或本仓库使用空值。建议使用 GenSMBIOS 生成，并先备份现有 EFI。

本公开包不包含 `EFI/Microsoft`，不含 Windows Boot Manager，也不包含原始机器专属配置备份。

## 配置概览

- OpenCore 图形启动菜单使用 GoldenGate 主题。
- CPU 身份仿冒配置为 Ice Lake，这是本机测试配置的一部分，不表示真实 CPU 变为 Ice Lake。
- S0ixStandby 与 DeepIdleInputWake 已启用。
- `SSDT-DEEPIDLE.aml` 已启用。
- CpuTopologyRebuild 已保留在 EFI 中，但未启用。
- 启动跑码和 OpenCore 调试输出已关闭。

## 下载

打开 [Releases](https://github.com/bdh2022/MateBook16s-2023-i5-13500H-EFI/releases)，下载 `MateBook16s-2023-i5-13500H-EFI-public.zip`。下载后可对照仓库根目录的 `SHA256SUMS.txt` 检查文件完整性。

## 参考项目

- [华为 MateBook 16s 2023 Hackintosh 项目](https://github.com/guojunwh/Huawei-MateBook-16s-2023-Hackintosh)
- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [WhateverXe](https://github.com/brandonedley/WhateverXe)
- [VirtualSMC](https://github.com/acidanthera/VirtualSMC)
- [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)

各驱动和工具仍受其各自上游许可约束。分发或修改二进制文件前，请检查并遵守相应许可证。本仓库用于学习和个人测试，不构成硬件兼容性保证。
