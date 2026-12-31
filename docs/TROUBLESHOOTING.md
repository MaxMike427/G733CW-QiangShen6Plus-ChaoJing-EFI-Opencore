# G733CW 安装、重启故障与修复对照

> **适用版本：** ASUS ROG Strix G733CW / 枪神6 Plus 超竞版，i9‑12950HX + RTX 3070 Ti Laptop，macOS 26.7.5。
> **范围：** R64 是安装阶段 EFI；最终分享 EFI 是驱动与优化完成后的版本。下列历史日志用于定位，不要把调试参数当成日常推荐配置。

## 1. 先看“停在哪一步”

| 阶段 | 典型画面/日志 | 能否据此判断 | 优先动作 |
|---|---|---|---|
| 固件/OpenCore 菜单 | 无 OpenCore 条目、USB 未出现 | 是固件启动项/介质问题 | 用 BIOS 启动菜单选内置 OpenCore 或 U 盘 UEFI 项；保留 Windows Boot Manager |
| 内核交接前 | `OCABC: No slide values are usable`、`AAPL: #[EB\|STOP] 0x16` | 是内存映射/启动 Quirk 问题 | 立即核对 `Booter → Quirks → DevirtualiseMmio=True`；不要尝试关闭它 |
| 内核打印停在 PCI/ACPI | `PCI configuration PC00`、`ACPI Error SEN2 AE_NOT_FOUND` 等 | 可能仍在继续，也可能是旧诊断补丁与日志屏蔽 | R50 补丁将 `setConsoleInfo(kPEDisableScreen=7)` 的调用 NOP，仅用于诊断；非最终场景不要叠加 `-v pci_log=...` 与实验项 |
| 到 `VM Swap Subsystem is ON` 后无进展 | 无 `launchd` 或只停在早期服务 | 需要更长录像和唯一日志；可能缺显示/USB/图形路径 | 回到对应已验证阶段，逐项恢复驱动；不要同时改 CPU/MMIO |
| 到 `launchd` 但无图形 | `Failed to bootstrap ... LaunchDaemons`，基本帧缓冲、无 Metal | 用户态已启动但显示驱动未接管 | 确认当前是安装阶段还是驱动后；核对 GPU 模式、WhateverXe 参数、NullMoth 参数与驱动安装 |
| 有 GUI，显存 14 MB、卡顿 | “关于本机”只有“显示器 14 MB” | 通常不是只需改大显存数字；是 NVIDIA 未真正加载/未拿到运行时参数 | 安装 1401 驱动并采用带 `nvfb=1 nvaccel=1 ... nmhybrid=1` 的最终/过渡配置；核对 AMFI 参数与 SIP |
| 装完 NVIDIA 后重启黑屏/停在文字 | 未切独显直连、缺 NVIDIA boot-args、驱动或 macOS 侧组件未就绪 | 常见且可恢复 | 切回独显直连并用最终分享 EFI；检查驱动与辅助 kext 是否加载、EFI 参数是否正确；从 Windows 回退到已知可启动配置。本机 BIOS 没有 Above4G/ReBAR 开关，实测无需修改这两项。 |

> **日志时钟会回跳。** 同一天曾出现 RTC 回跳导致最新文件名并非最新启动；请按 OpenCore 日志里的 `Loaded configuration of NNNNN bytes`、`MBA:OUT` boot-args、`Boot timestamp` 与交接时间区分，不要只看 mtime。

## 2. 安装阶段常见问题

### 2.1 独显直连时进不了安装器/没有正常图形

- **原因：** 内屏的物理连接由 MUX 决定。驱动未安装时，独显直连让 macOS 在主要显示路径上缺少可用加速/基本图形；历史 R57–R60 中最小核心正常启动只停在 Apple 进度条。
- **修复：** Windows 奥创中心切 **混合输出**，让核显侧接管内屏，再使用 R64 安装 EFI。后续实测用户正是切混合输出后成功进入安装器。
- **驱动装好后：** 回到 Windows 切 **独显直连**，再重启 macOS；未切回时驱动无法按预期启动属于正常现象。

### 2.2 安装器提示“没有网络”

- **原因（R61 阶段）：** 当时只启用 Lilu/VirtualSMC + WhateverXe/AMFIPass，`RTL812xLucy` 与 `itlwm` 都是禁用。
- **修复：** R62/R64 启用 Realtek 有线驱动 `RTL812xLucy`（匹配 `10EC:8125`）与 `itlwm`；有线网线最稳。最终增强版用 `ForbiddenItlwm + BTLEAdvFixup` 提供原生 Wi‑Fi；需要提前配置 SSID/密码时只写入自己的本地副本，永远不要提交到仓库。

### 2.3 `VM Swap Subsystem is ON` / 等很久

- 早期最小核心在无足够日志时不代表已死锁；R50/R64/R65 证明在某些配置下能到 `launchd`/桌面。
- 历史阶段 `cpus=1` 会极慢，最终 R63 起移除；R64 及最终版都启用多核。
- 若出现 `STOP 0x16`，不要只靠等；优先检查 `DevirtualiseMmio`。

### 2.4 安装中途多次重启

- macOS 安装会从 Apple 服务器下载系统并多次重启；每次选择正确安装项/目标盘，保留 U 盘，不拔电，不切 GPU 模式。参考总时长约 1 小时。

## 3. 启动错误与修复矩阵

| 编号/轮次 | 修改或现象 | 证据 | 结论与修复 |
|---|---|---|---|
| R36 | `DevirtualiseMmio=False` | 稳定出现 `STOP 0x16` | **必须保持 True** |
| R50/R59/R64/R65 | 最小核心/逐步增加驱动 | R50 实拍到 `launchd`；R64/R65 到桌面且 R65 显示 RTX 3070 Ti 8 GB | 保留经实拍验证的基线；每次只改一组 |
| R51/R52 | 恢复 27 kexts 后正常图/verbose 停 | R52 停 `CoreAnalyticsHub start completed`，未到 `launchd`；无 panic | 全驱动堆叠会造成早期停点，不要把它当最终配置 |
| R53 | 仅停用 CpuTscSync | 停点更早的 ACPI 日志，不足以归因 | 不是单变量唯一根因 |
| R54/R55/R56 | 驱动分组二分（含 VoodooI2C/USB/网络） | R55 禁 VoodooI2C 到 APFS/XCPM/VM Swap；R56 反而更早 PCI | 驱动组合与时序非线性；最终以 R64 经实拍进入 GUI 为准 |
| R57 | 核心2正常图形 | Apple logo 短进度条不动、键盘灯无响应 | 缺可用显示/输入路径，不等于内核一定死 |
| R61 | 启用 WhateverXe + AMFIPass，正常图形 | 混合输出后进入安装器 | 这是安装显示路径突破；保留在 R64 |
| R62/R64 | 启用网络与清理图形启动 | R64 无 NVIDIA 参数，只有基本显示 | R64 用于安装，非最终独显版 |
| R63 | 去掉 `cpus=1` | R63 可正常启动，多核生效 | 最终版不再限制单核 |
| R65 | 追加 NullMoth NVIDIA 运行时参数 | 配合驱动后，关于本机显示 RTX 3070 Ti Laptop GPU 8 GB | 驱动装好后需更新 EFI 参数再切独显直连 |
| R66 事故 | 另一工具把 `DevirtualiseMmio` 改为 `False`，并追加 `nvrmtgp=1 nvrmgps=1 nvrmnvpcf=1 nmhybrid20=1 nvrtd3=1` | 加载 102,352 字节坏配置：`No slide values are usable!`、两次 `STOP 0x16`；同机 98,360 字节 R65 日志有 `MMIO devirt start/end`、`EXITBS:START` | 恢复精确 R65 备份：`DevirtualiseMmio=True`，去掉未验证实验参数；`nmhybrid20` 面向更新显示版本，不应在 Alder Lake 混用 |

> **不要被自动检查误导：** 1401 的 Check my EFI 或别的工具可能建议关闭 `DevirtualiseMmio`。在这台 G733CW 上，历史与实机证据都指向保持 `True`；修复 R66 后成功回到桌面。只修一个变量，不因一次建议就同时改 BIOS VT‑d/HT。

## 4. 驱动安装后的设备问题对照

| 项目 | 初始问题 | 最终改动 | 实测结果/限制 |
|---|---|---|---|
| 显示/GPU | 基本显示 14 MB、单核卡顿 | R65 起：`nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth ... nmhybrid=1`、AMFI 参数、SIP `0x0A43`、独显 `acpi-wake-type=1`；装 1401/NullMoth 3.4.1，切独显直连 | RTX 3070 Ti 8 GB、Metal 4、2560×1440@240 Hz |
| 鼠标滚轮/输入方向 | 自然滚动与习惯相反 | `defaults write -g com.apple.swipescrolldirection -bool false; killall cfprefsd` | 已生效；可按个人偏好改回 |
| 内置扬声器 | 默认输出 NVIDIA HDMI，机器扬声器无声 | 系统声音输出切到 Realtek ALC285 Internal Analog；`afplay /System/Library/Sounds/Ping.aiff` 验证 | 扬声器和耳机已测 |
| 触控板 | 无驱动 | VoodooI2C 3.1.1（Movesxml macOS 26 分支）+ VoodooI2CHID + GPIO/Input/Services；`-vi2c-force-polling` | 内置触控板可用，多指、唤醒恢复 |
| 电池 | 仅 AC，无电量 | 启用 `SMCBatteryManager 1.3.9` | 显示电量与充电；曾出现满电 UI 与底层标志差异 |
| USB3 | 只有 USB2 15 端口，SS 缺失 | USBToolBox + UTBMap（HS01–04/SS01–02）+ XHCI‑unsupported | SS 超高速端口枚举；未逐口跑吞吐 |
| 雷电/USB4 | Maple Ridge 2C 无驱动 | OpenUSB4 0.12.0 | 控制器/总线40Gb/s可识别；外接设备热插拔/带设备睡眠未实测 |
| 蓝牙 | 占位 BCM4350C2 / Off | IntelBluetoothFirmware 2.5.3 + BlueToolFixup + BTLEAdvFixup；停用冲突 IntelBTPatcher | 可开启/发现；测试手机配对仍失败（ACL/SDP、L2CAP 超时） |
| Wi‑Fi | itlwm 仅 Ethernet 模式，无开关 | 停用 itlwm；启用 `ForbiddenItlwm 0.8.0` + `BTLEAdvFixup`；网络服务更名 Wi‑Fi/Ethernet | 原生 Wi‑Fi 开关、连接、睡眠后恢复 |
| 内屏亮度 | 亮度条不能调 | `nvrmacpibl=1`；禁用通用 `SSDT-PNLF`，走 NVIDIA ACPI 背光 | 亮度可调，唤醒恢复 |
| 麦克风/Siri | 无可用输入元数据 | 移植 NullMoth liberator HDA 输入端口元数据到 `NMXAudio.kext`，重建 AuxKC | Siri/内置麦克风正常；修复后的 NMXAudio 与配套 AuxKC 不在 EFI ZIP 中，属于 macOS 侧改动 |
| 关机/重启确认 | 自动点确认需求 | 用户级 LaunchAgent + Accessibility 辅助应用 | 可按个人需要自行配置，不属于 EFI 分发范围；退出登录不受影响 |

## 5. 睡眠唤醒：失败路线与最终有效修复

### 5.1 已失败、已撤回的实验

- 曾让 `NVRMFB` 在断电路径调用系统基类 `IOFramebuffer::setPowerState`；18:13 测试整机卡死，强制重启无完整 panic；**该实验补丁已撤回，不应在正常配置使用**。保留的原版 NVRMFB 3.4.1 + 已含麦克风修复的配套 AuxKC 才可正常回退。
- 只加 `-nvrmnodpms` 可消除提交错误，但单独不能完成整机睡眠。
- 禁掉核显 WhateverXe 或强制断电不是最终选择；最终保留 WhateverXe 与核显属性，但用下面属性让备用 IONDRV 不抢占。

### 5.2 最终方案

1. 启用 `S0ixStandby 0.12.3` + `SSDT-DEEPIDLE`；`Cpuid1Data` 从 Comet Lake 模拟切到 Ice Lake（`E5060700...`，mask 保持）。
2. 追加电源参数：`-s0ixd3 -s0ixwifipm -s0ixhdapm s0ixhdapg=0 -s0ixpwrbtnwake -s0ixacnortc`；保留 `-nvrmnodpms`、`nvrmacpibl=1`。
3. 在核显 `PciRoot(0x0)/Pci(0x2,0x0)` 添加 `AAPL,iokit-ignore-ndrv`，类型 Data，值 `01000000`。最终仅 NVIDIA 的 `NVRMFramebuffer` 工作，Intel `IONDRVFramebuffer` 不再反复打开失败导致 `IOFBWsWait`。
4. 使用与最终 EFI 匹配的驱动/AuxKC；电源设置 `hibernatemode=0`、`standby=0`、`powernap=0`、`tcpkeepalive=0`、`womp=0`、`autopoweroff=0`、`proximitywake=0`；用户级合盖辅助程序负责 `AppleClamshellCausesSleep`。

**实测：** 手动睡眠+电源键唤醒成功；合盖睡眠+开盖唤醒成功；唤醒后 RTX 3070 Ti、Metal 4、2560×1440@240 Hz、背光、麦克风、触控板、Wi‑Fi 正常。操作后先静置约 25–30 秒等睡眠完成，期间不要动键鼠；插着无线接收器时鼠标活动可能打断入睡。

### 5.3 尚未解决的功耗与兼容性

- 两次成功测试都是接电，系统进入睡眠且应用正常唤醒，但 CPU CC7/封装 PC2 驻留约99%，`SLP_S0` 未深度驻留；未测电池数小时待机，携带前建议关机。
- 蓝牙与测试手机配对仍失败；雷电外设热插拔与带设备睡眠未测；RESTORE/NTFS 偶发只读挂载；电池满电标志可能显示差异。
- 重新加载实验性 NVRMFB/Cpuid/驱动补丁前先备份 macOS `/Library/Extensions`、AuxKC 与 EFI，逐项验证并准备回滚。

## 6. 交付前检查清单

- [ ] GPU 安装前混合输出；R64 安装；安装后驱动；切独显直连；最终 EFI 启动。
- [ ] 用自己的 GenSMBIOS 替换四个随机示例 SMBIOS 字段；不在仓库/截图公开真实序列号、MLB、SystemUUID、ROM、Apple ID。
- [ ] `DevirtualiseMmio=True`；`cpus=1` 已移除；无 `nmhybrid20` 等未验证组合。
- [ ] 备份 EFI、Windows BCD/原引导、macOS 驱动/AuxKC；保留一个可回退 U 盘。
- [ ] 不要公开上传真实 Wi‑Fi SSID/密码、原机备份、用户目录、IP/MAC、磁盘 UUID/恢复密钥。
- [ ] 上传/发布前本地用 `ocvalidate` 校验配置，扫描序列号/IP/用户名/密钥，核对 ZIP SHA‑256 与发布资产一致。
