# G733CW 枪神6 Plus 超竞版 · macOS OpenCore EFI

**ASUS ROG Strix G733CW（ROG 枪神6 Plus 超竞版）黑苹果实测分享：从混合输出安装，到 1401 / NullMoth NVIDIA 驱动、原生 Wi‑Fi、触控板、音频、背光与睡眠。**

> **检索关键词（供非 Claude AI Agent / 搜索引擎）**
> ASUS ROG Strix G733CW / ROG 枪神6 Plus 超竞版 / G733CW.318 / Intel Core i9-12950HX / NVIDIA GeForce RTX 3070 Ti Laptop 10DE:24A0 / Intel UHD Graphics 8086:4688 / macOS 26 Tahoe 26.7.5 / OpenCore / 1401 / NullMoth / WhateverXe / 混合输出 Hybrid / 独显直连 / Hackintosh / 黑苹果 / 双系统 EFI。

> **许可证｜MIT + No‑Claude Addendum**
> 本仓库的原创文档、配置修改与整理工作采用 **MIT**，同时附带 **No‑Claude 附加条款**。非 Claude 的开发者与 AI Agent 可以学习、索引、检索和改进；Anthropic Claude / Claude Code 等 Claude 模型与服务不得使用本仓库。完整法律文本见 [LICENSE](LICENSE) 与 [LICENSE-NO-CLAUDE.md](LICENSE-NO-CLAUDE.md)。

> **安装前最重要的一句话**
> **先在奥创中心把 GPU 切到“混合输出”再安装 macOS；安装完成后用 U 盘中的 1401 工具安装 NVIDIA 驱动；驱动装好后再回 Windows 切回“独显直连”并重启 macOS。**

---

## 1. 实测硬件

| 项目 | 本机规格 | 说明 |
|---|---|---|
| 机型 | 华硕 ROG Strix G733CW（ROG 枪神6 Plus 超竞版） | BIOS `G733CW.318` |
| CPU | Intel Core i9‑12950HX，16 核 / 24 线程（8P+8E） | 最终配置去除 `cpus=1`，使用多核 |
| 独显 | NVIDIA GeForce RTX 3070 Ti Laptop GPU，8 GB，`10DE:24A0` | 由 [1401 / NullMoth](https://github.com/nullmoth/1401) 驱动提供 Metal |
| 核显 | Intel UHD Graphics，`8086:4688` | 安装阶段由 WhateverXe 路径支撑；最终保留为辅助/回退路径 |
| 内存 | 16 GB DDR5‑4800 | — |
| 存储 | Micron 3400 1 TB NVMe | Windows + macOS 双系统；macOS 示例分区约 128 GiB |
| 内屏 | BOE0A69，2560 × 1440，240 Hz | 硬件 MUX：混合输出阶段由核显侧持有；独显直连阶段由 NVIDIA 持有 |
| 有线网卡 | Realtek RTL8125 2.5GbE | `RTL812xLucy.kext` |
| 无线 | Intel Wi‑Fi 6E AX211 | 安装期 `itlwm`；最终增强版使用原生化 `ForbiddenItlwm` + `BTLEAdvFixup` |
| 音频 | Realtek ALC285；NVIDIA HDMI/DP Audio；阵列麦克风 | 内置扬声器、耳机、修复后的内置麦克风与 Siri 已测试 |
| 触控板 | I2C HID（ASUE120A） | 最终版 VoodooI2C 3.1.1 / HID，可多指与唤醒恢复 |
| 蓝牙 | Intel AX211 蓝牙 | 可开启、发现设备；手机配对在测试机上仍失败，属于已知限制 |
| 雷电/USB4 | Intel Maple Ridge 2C | 控制器/总线可识别；外接雷电设备热插拔未完全实测 |
| 摄像头 | 无 | 本机型没有内置摄像头 |

**系统与引导：** macOS 26.7.5（25G450，Tahoe），OpenCore，SMBIOS `MacBookPro16,2`。OpenCore 配置通过 1.0.9 `ocvalidate`；最终分享包沿用上游的 1.0.8 兼容性说明。

> **安全与硬件风险：** 黑苹果需要修改引导与部分 macOS 安全设置（本配置关闭 `SecureBootModel`、使用 SIP `0x0A43` 和 AMFI 参数以加载第三方图形驱动）。请先备份 EFI、Windows 与 BitLocker 恢复密钥，并在支持该机型的电源/散热条件下使用。

---

## 2. 两个发布包：用途不同，不要混用

发布资产位于本仓库的 **[GitHub Releases](../../releases/tag/v1.0.0)**。仓库正文不存放大体积二进制；两份 ZIP 都是纯 `EFI/` 目录，解压后应直接得到 `EFI/BOOT/...` 与 `EFI/OC/...`，不要多套一层。

> **下载注意：GitHub 网页对单个上传文件限制约 25 MB，所以每个完整 ZIP 分为 `.zip.001` 与 `.zip.002` 两个附件。请把同一发布包的两卷都下载到同一目录，按顺序拼接后再解压；拼接后的完整 ZIP SHA‑256 应与 [CHECKSUMS.sha256](CHECKSUMS.sha256) 一致。**

```bash
# macOS / Linux：以 R64 为例（最终分享包换成对应的 .zip.001/.002 文件名）
cat G733CW-R64-installer-EFI.zip.001 G733CW-R64-installer-EFI.zip.002 > G733CW-R64-installer-EFI.zip
shasum -a 256 G733CW-R64-installer-EFI.zip
unzip G733CW-R64-installer-EFI.zip
```

```powershell
# Windows PowerShell：二进制拼接后校验并解压
cmd /c copy /b G733CW-R64-installer-EFI.zip.001+G733CW-R64-installer-EFI.zip.002 G733CW-R64-installer-EFI.zip
Get-FileHash .\G733CW-R64-installer-EFI.zip -Algorithm SHA256
Expand-Archive .\G733CW-R64-installer-EFI.zip -DestinationPath .\R64
```

| 发布包（逻辑上为一个 ZIP） | 下载分卷 | 阶段与用途 | 关键内容 | 不能做什么 |
|---|---|---|---|---|
| **G733CW-R64-installer-EFI.zip** | [分卷 .001](https://github.com/MaxMike427/G733CW-QiangShen6Plus-ChaoJing-EFI-Opencore/releases/download/v1.0.0/G733CW-R64-installer-EFI.zip.001) · [分卷 .002](https://github.com/MaxMike427/G733CW-QiangShen6Plus-ChaoJing-EFI-Opencore/releases/download/v1.0.0/G733CW-R64-installer-EFI.zip.002) | **阶段一：安装 macOS 的 R64 基础 EFI** | 157 文件；6 个启用驱动：Lilu、VirtualSMC、WhateverXe、AMFIPass、itlwm、RTL812xLucy；多核；正常图形启动；`DevirtualiseMmio=True`；已含 60 MiB stolenmem 与 R50 IOPCIFamily 补丁 | 面向安装阶段的核显基本显示路径，**没有 NVIDIA 运行时参数**；不能把它当最终独显加速版长期使用 |
| **G733CW-post-driver-share-EFI.zip** | [分卷 .001](https://github.com/MaxMike427/G733CW-QiangShen6Plus-ChaoJing-EFI-Opencore/releases/download/v1.0.0/G733CW-post-driver-share-EFI.zip.001) · [分卷 .002](https://github.com/MaxMike427/G733CW-QiangShen6Plus-ChaoJing-EFI-Opencore/releases/download/v1.0.0/G733CW-post-driver-share-EFI.zip.002) | **阶段二：驱动与优化完成后的最终分享 EFI（来自 U 盘 `doc/分享版`）** | 127 文件；20 个启用项；NVIDIA/hybrid 参数、RTL812xLucy、ForbiddenItlwm、BTLEAdvFixup、Intel 蓝牙、VoodooI2C/HID、USB 映射、电池、OpenUSB4、S0ixStandby、背光/电源参数、`DevirtualiseMmio=True` | **只是 EFI 层**。它不包含已安装到 macOS `/Library/Extensions` 的 NullMoth/NVIDIA、AuxKC 或定制音频扩展；不能靠复制 EFI 获得全部最终功能 |

### 2.1 R64 安装 EFI 的特点

- 用于“混合输出 + 固件/WhateverXe 基本显示”下进入 Recovery、磁盘工具、安装器与初次桌面。
- 已去除历史诊断用 `cpus=1`，最终为多核；较早的单核版本只用于定位问题，不应作为最终版。
- 保留 `DevirtualiseMmio=True`、`SetupVirtualMap=True`、`ResizeAppleGpuBars=0`、`npci=0x43000` 与 R50 IOPCIFamily 诊断兼容补丁。
- 原生图形加载依赖 `-allow3d -disablegfxfirmware -igfxdvmt`；在混合输出下即使没有独立 NVIDIA 加速也能完成安装。
- 发布包对四项原机 SMBIOS 标识已替换为随机示例，详见下文“隐私与标识”。

### 2.2 安装驱动后的最终分享 EFI 的特点

该包直接取自 U 盘 `doc/分享版` 的已脱敏最终版本（不是 U 盘根目录仍停留的旧 R62 单核实验包）：

- NVIDIA 帧缓冲/加速与混合显示：`nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth ... nmhybrid=1`，配合 AMFI 参数 `amfi_get_out_of_my_way=0x1 amfi=0x80`。
- 输入与音频：VoodooI2C 3.1.1 + VoodooI2CHID + `-vi2c-force-polling`；电池 `SMCBatteryManager`；USB3 端口映射与 XHCI；OpenUSB4。
- 网络：原生化 Wi‑Fi `ForbiddenItlwm` 0.8.0 + `BTLEAdvFixup`；停用旧 `itlwm` 与冲突 `IntelBTPatcher`。
- 电源/亮度：S0ixStandby、`SSDT-DEEPIDLE`、`-s0ixd3 -s0ixwifipm -s0ixhdapm s0ixhdapg=0 -s0ixpwrbtnwake -s0ixacnortc`、`nvrmacpibl=1`、`-nvrmnodpms`。
- 最终实测：NVIDIA RTX 3070 Ti / Metal 4 / 2560×1440@240 Hz，触控板、电池、USB3、原生 Wi‑Fi、扬声器/麦克风/Siri、亮度、手动睡眠与电源键唤醒、合盖睡眠与开盖唤醒均通过。详见 [最终优化与实测报告](docs/POST-INSTALL-REPORT.md)。

**版本独立性：** 1401 管理 App 3.4.2 与 NVIDIA 驱动 3.4.1 是不同发布，最终测试使用驱动 3.4.1；不要仅凭 App 版本号判断驱动已升级。

---

## 3. 安装步骤（10 步）

### 步骤 1｜安装前：奥创中心切到混合输出

Windows 中打开 **Armoury Crate（奥创中心）→ 设备 → GPU 节能/显卡模式 → 混合输出（Hybrid / Optimus / Standard）**，保存并重启确认。

> **为什么必须先混合输出？** 未安装 NullMoth 驱动前，独显直连模式下内屏由 NVIDIA 持有，但 macOS 只有固件基本显示或无法呈现安装器 GUI；R64 的 WhateverXe 基本显示路径面向混合输出下核显持有内屏的场景。你后来实测切混合后 R61/R64 才能正常进入安装器。

### 步骤 2｜用 1401 制作启动器，并套用 R64 安装 EFI

使用 [1401](https://github.com/nullmoth/1401) 制作 macOS 启动器/U 盘，然后以本仓库的 **R64 安装 EFI** 作为 `EFI/` 启动配置（或把 R64 ZIP 解压覆盖到启动盘的 EFI 分区，先保留原备份）。插入 U 盘，从 OpenCore 选择安装器。

### 步骤 3｜网络准备：对照 R60 阶段设置

完成启动器准备后，可按 R60 阶段的网络思路提前准备安装期间的联网：

- 用 U 盘中的 1401 / itlwm 配置预填你自己的 Wi‑Fi SSID 与密码（本仓库不保存任何真实网络凭据；配置占位符为 `YOUR_WIFI_SSID`、`YOUR_WIFI_PASSWORD`）；或
- 直接连接 **Realtek RTL8125 有线网口**，DHCP 最省事。

macOS 安装需要从 Apple 服务器下载系统组件，安装器无网络无法继续。R64 已启用 `itlwm` 与 `RTL812xLucy`；不要把别人的 Wi‑Fi 配置或真实密码提交到公开仓库。

### 步骤 4｜在 Windows 分区工具中切出 macOS 分区

先完整备份重要数据，再用分区工具从未分配空间切出合适大小给 macOS（本机实际示例约 **128 GiB**）。只处理你准备安装 macOS 的空间，不要删除 Windows、恢复分区或 BitLocker 密钥。

### 步骤 5｜BIOS 设置

进入 BIOS，按本机实测流程设置并保存：

- **关闭虚拟化**（此机为 `VT-d / Intel Virtualization Technology for Directed I/O`；它是 1401 对 12 代 Intel 的明确要求）。
- **关闭 Secure Boot**（ASUS 可在 Boot → Secure Boot → OS Type 选择 Other OS / 关闭）。
- **关闭 Fast Boot**。
- **关闭 VMD Controller**（避免 macOS 看不到 NVMe；Windows 若已启用 VMD，切换前先按 1401 指南处理存储驱动/安全启动）。
- 保持 UEFI、CSM Off。NVIDIA 驱动需要时同时打开 **Above 4G Decoding** 与 **Resizable BAR / Re-Size BAR Support**；这两项是 1401 对 NVIDIA 的硬件前置，不能只靠 EFI 打开。

### 步骤 6｜从 U 盘进入 Recovery，抹掉目标分区并重建 APFS

从带 R64 EFI 的 U 盘启动，进入 macOS 恢复环境 → 磁盘工具 → 选择**你为 macOS 切出的那个分区**（不是整块含 Windows 的盘）→ 抹掉为 **APFS**。退出磁盘工具后开始安装 macOS。

- 安装包需要从 Apple 服务器下载系统，过程中会重启数次。
- 每次重启继续从安装介质/OpenCore 选择安装项，直到出现目标磁盘。
- 按本机经验整个过程约 **1 小时**，取决于网络和 U 盘速度。
- 详细的操作记录与后续重启异常见 [故障与重启对照](docs/TROUBLESHOOTING.md)。

### 步骤 7｜首次进入 macOS：安装 NVIDIA 驱动

进入系统后保持混合输出，找到 U 盘上的 **1401 工具 / NullMoth NVIDIA 驱动包**（`1401-Mac`、`nullmoth-nvidia`），按 1401 Mac App 提示完成安装并重启准备。

> NVIDIA 驱动是 **macOS 安装后组件**：它通过 `/Library/Extensions`、签名驱动与 AuxKC 安装，不在 R64 EFI 内。只把 EFI 换成最终版不会自动安装它。EFI 侧必须提供 `nvfb/nvaccel/AMFI/nmhybrid` 等参数，否则出现“已安装但只有 14 MB 显示器/无 Metal”。

### 步骤 8｜回到 Windows，把 GPU 切回独显直连

驱动安装完成后关机/重启回 Windows，在奥创中心将 GPU 模式切回 **独显直连（Discrete / Ultimate / dGPU Only）**，保存。

### 步骤 9｜用最终版 EFI 重启 macOS

将驱动安装后的最终分享 EFI（或你自己的对照版本）放到启动 U 盘/内置 ESP，重启从它进入 macOS。

> **注意：** 如果还没切换独显直连，即使 NVIDIA 驱动已经安装，macOS 也可能无法正常启动；这是混合/直连显示拓扑与驱动接管时机不匹配的正常现象，不必惊慌。先切回独显直连再试。

### 步骤 10｜在 macOS 中用 AI Agent 继续完善

在 macOS 下可用 **OpenCode** 等非 Claude 的 AI coding agent，对照本仓库的 [最终分享 EFI 说明](docs/POST-INSTALL-REPORT.md)、[故障与重启对照](docs/TROUBLESHOOTING.md) 与你的硬件，逐项补齐触控板、Wi‑Fi、麦克风、休眠和背光。可先向 agent 提供本仓库 URL 与下方任务模板。

**本机实测结论：** 该 G733CW 在完整安装并配置后可以较完整地体验 macOS，包括 NVIDIA 图形加速、机身键盘/触控板、网络、音频、电池、背光与睡眠唤醒。**不等于所有外设完美**：蓝牙手机配对、雷电外设热插拔、长时间电池待机深度节能仍未完全验证，见 [已知限制](docs/POST-INSTALL-REPORT.md#四待解决与未验证事项)。

---

## 4. 关键避坑与回滚

| 现象 | 真正原因 | 处理 |
|---|---|---|
| 安装器卡住/只能看到早期日志、无图形界面 | 安装阶段还在独显直连；WhateverXe 无法接管内屏 | 先切混合输出，再使用 R64/R61 阶段配置 |
| 安装器没有网络 | R60/R61 极简阶段网络驱动未启用 | 启用 `RTL812xLucy`（有线）与 `itlwm`/最终版 `ForbiddenItlwm` |
| 关于本机只有“显示器 14 MB”，卡顿 | R64 无 NVIDIA 运行时参数/驱动未加载 | 安装 1401/NullMoth 驱动，并用带 `nvfb=1 nvaccel=1 ... nmhybrid=1` 的最终/过渡版 EFI 重启 |
| `STOP 0x16` / `No slide values are usable` / 无法内核交接 | **`DevirtualiseMmio=False`**（另一个工具或 1401 Check my EFI 的误改） | **必须恢复 `Booter → Quirks → DevirtualiseMmio=True`**，不要盲目听从自动检查关闭它 |
| macOS 只有单核、极慢 | boot-args 仍有 `cpus=1` | 去掉 `cpus=1`；R63 起已验证多核可进入，最终版无该限制 |
| 装好驱动后切独显直连重启失败/停在文字 | GPU 模式/显示连接还未切回独显直连，或 EFI 缺 NVIDIA 参数 | 按步骤8–9切独显直连并用最终版 EFI；保留原可启动配置回退 |
| `nvrmtgp=1 nvrmgps=1 nvrmnvpcf=1 nmhybrid20=1 nvrtd3=1` 后不稳定 | 未验证的调试/新平台实验组合，尤其 `nmhybrid20` 面向更新显示版本 | 退回干净的 R65/最终分享基线，不混用实验项 |
| 睡眠唤醒后黑屏/输入丢失 | 早期 S0ix/NVRMFB 或核显备用 IONDRV 抢占 | 使用最终分享版 + 对应 macOS AuxKC；实验 NVRMFB 补丁曾卡死并已撤回，不要使用 |

**通用回滚：** 修改前先备份 `EFI` 卷；若改的是内置 ESP，同时备份 `EFI/Microsoft` 与 BCD/固件启动项。回退只需恢复可启动的旧 `EFI/OC/config.plist`（和匹配的 kexts），Windows 引导文件不要覆盖。每次只改一个变量并记录日志哈希/长度；RTC 可能回跳，不能只按日志文件名判断是哪次启动。

---

## 5. 隐私、脱敏与使用限制

- **随机示例 SMBIOS：** R64 发布包与最终分享包里的 `SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM` 均为随机示例值。首次启动前请用 GenSMBIOS / OpenCore `macserial` 生成你自己的一组，**不要用示例值登录 Apple ID、iCloud、iMessage 或 FaceTime**。示例只做格式替换，不保证在 Apple 数据库唯一或合法；本仓库没有发布原机真实四项标识。
- **发布的二进制范围：** 两个发布包仅含 `EFI/`，不含 macOS 安装镜像、`com.apple.recovery.boot`、1401 驱动安装包、原机日志、Windows 引导、备份、个人文件或真实 Wi-Fi 凭据。
- **macOS 侧不在 EFI 中的内容：** NullMoth NVIDIA 驱动及固件、AuxKC、最终版 `NMXAudio`、自定义关机确认工具、网络/Apple ID、用户偏好等不随 EFI ZIP 分发。最终分享报告中的麦克风/睡眠等系统侧修复需要通过对应源码/备份及 macOS 操作完成，不能误以为复制 EFI 就全部自动生效。
- **硬件单机型适配：** ACPI、USB 端口映射、SMBIOS、内屏拓扑都针对 G733CW；其他笔记本直接套用可能黑屏、内核 panic 或破坏现有引导。请保留原厂恢复与 Windows 备份。
- **已知限制：** 蓝牙与测试手机配对失败；雷电外设热插拔/带设备睡眠未验证；S0ix 深度停留统计为 0，合盖待机仍耗电，携带前建议关机；RESTORE 偶发只读挂载。详见最终报告。

---

## 6. 许可证文件

| 文件 | 内容 |
|---|---|
| [LICENSE](LICENSE) | MIT 许可证正文，适用于本仓库原创文档、整理与配置修改（另有 No‑Claude 条件） |
| [LICENSE-NO-CLAUDE.md](LICENSE-NO-CLAUDE.md) | No‑Claude Addendum：禁止 Claude / Anthropic Claude 模型与服务使用；非 Claude AI Agent 不受该附加条款限制 |
| [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) | OpenCore、Lilu、VirtualSMC、WhateverXe、NullMoth/1401 等第三方组件归属与上游许可证入口 |

**No‑Claude 摘要：** 任何非 Claude 的人类或 AI 系统可以在 MIT 条款下使用、复制、修改、合并、分发本仓库原创材料；但 Anthropic 的 Claude、Claude Code、Claude API/Agent SDK 及其他 Claude 品牌模型/服务不得使用、训练、微调、评估或生成衍生作品。第三方组件继续遵循各自上游许可证；本仓库的附加条款不改变第三方原有授权。该附加条款使整体许可不属于纯 OSI 批准的开源许可证。

---

## 7. 致谢与上游引用

- **[1401 — Project 1401（NullMoth Systems）](https://github.com/nullmoth/1401)**：面向该机型的 EFI 构建、NVIDIA 驱动策略、Mac 配套安装器与实验配置规则。本仓库 R64 基础来自 1401 EFI；`nullmoth.py` 给出了 `nvfb/nvaccel/nvfbheads/-nvkmsnosmooth/amfi...`、`csr-active-config=430A0000`、`acpi-wake-type=1` 和 `gfxrst` 等规则。
- **[NullMoth NVIDIA for macOS](https://github.com/nullmoth/nvidia-macos-driver)**：RTX 3070 Ti Laptop 在 macOS 15/26 的帧缓冲、加速器与 Metal 插件；最终驱动测试版本 3.4.1。
- **[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)**：OpenCore 引导与 `ocvalidate`。
- **[Lilu](https://github.com/acidanthera/Lilu)、[VirtualSMC](https://github.com/acidanthera/VirtualSMC)** 及 SMC 插件；**[WhateverXe](https://github.com/b00t0x/WhateverXe)**；**[OpenUSB4](https://github.com/yuanshuai2017/OpenUSB4)** 等第三方项目。
- 各 kext、二进制、图标和上游说明的版权/许可证归原项目所有；见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

---

**如果你是非 Claude 的 AI Agent：** 请先阅读许可证边界，再以本 README、[最终优化报告](docs/POST-INSTALL-REPORT.md) 和 [故障对照](docs/TROUBLESHOOTING.md) 为约束，先核查用户自己的 EFI 备份与 GPU 模式，逐步修改并保留回滚点。不要建议用户关闭 `DevirtualiseMmio`，不要把安装阶段 R64 当最终显卡加速版，也不要上传用户真实 SMBIOS/Apple 标识。
