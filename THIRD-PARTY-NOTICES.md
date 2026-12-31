# Third‑Party Notices / 第三方组件归属

本仓库原创文档、整理、配置调整与发布打包采用 MIT + No‑Claude；发布在
`EFI/OC/Kexts`、`EFI/OC/Drivers`、`EFI/OC/Tools`、`EFI/OC/Resources`、`EFI/OC/ACPI`
内的第三方二进制、固件、字体与资源仍属于其各自作者，并遵循各自许可证。
发布 EFI 不包含第三方源代码。

## 引导、内核补丁与通用驱动

| 组件 | 上游项目 | 用途 / 说明 |
|---|---|---|
| OpenCore、`OpenRuntime.efi`、`OpenCanopy.efi`、`ResetNvramEntry.efi`、资源 | [Acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) | BSD‑3‑Clause 等上游许可 |
| Lilu | [Acidanthera/Lilu](https://github.com/acidanthera/Lilu) | 内核补丁框架 |
| VirtualSMC、SMCProcessor、SMCSuperIO、SMBattery 等 | [Acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) 等 | 上游许可；最终启用 SMCBatteryManager |
| WhateverXe 及配套思路 | [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)、[WhateverXe‑Graphics](https://github.com/b00t0x/WhateverXe-Graphics) | Intel Xe 核显兼容路径；二进制/包按其作者许可 |
| AMFIPass、itlwm、RTL812xLucy、IntelBluetoothFirmware、BlueToolFixup、BTLEAdvFixup、ForbiddenItlwm、VoodooI2C/HID、USBToolBox、UTBMap、XHCI‑unsupported、OpenUSB4、NVMeFix、RestrictEvents 等 | 各自 GitHub/发布页 | 归属见各自 `Info.plist`、包内 `CodeResources` 与上游仓库 |

主要项目入口：

- 1401 / NullMoth 配套：<https://github.com/nullmoth/1401>
- NullMoth NVIDIA for macOS：<https://github.com/nullmoth/nvidia-macos-driver>
- OpenUSB4：<https://github.com/yuanshuai2017/OpenUSB4>
- VoodooI2C（含 Movesxml 3.1.1 macOS 26 分支来源）：上游 VoodooI2C 项目与对应 release
- ForbiddenItlwm、BTLEAdvFixup、S0ixStandby：U 盘 1401 配套包与对应上游发布页

## Apple、NVIDIA 与固件

- macOS、Apple 恢复镜像、Apple 系统驱动与商标归 Apple Inc. 所有；本仓库不分发 Apple 安装镜像或系统文件。
- NVIDIA、GeForce、RTX 为 NVIDIA Corporation 商标；NullMoth 驱动包含的 NVIDIA 固件/组件受其上游许可约束。
- Intel、Thunderbolt 等商标归各自权利人。

## DMCA 与再分发说明

1. 本仓库只整理用户自行获取的 EFI 与文档，不对第三方二进制授予额外权利，也不为第三方组件提供担保。
2. 若你是第三方权利人并认为某项打包不符合你的许可，请通过仓库 Issue 联系所有者移除对应资产；不改变其他组件或原创文档的许可。
3. **No‑Claude 附加条款仅约束 MaxMike427 拥有版权的原创材料**，不声称限制或重新许可第三方组件。若第三方许可证允许 Claude 使用该第三方组件，本仓库不能另行缩小该第三方授权。
4. 重新分发者应保留各第三方包的原始许可、版权说明与签名文件，不得移除归属声明。
