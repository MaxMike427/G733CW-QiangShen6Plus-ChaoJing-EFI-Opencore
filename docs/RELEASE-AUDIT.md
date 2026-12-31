# 发布前隐私与完整性审计

审计日期：2026-12-31（Asia/Shanghai）。审计只在本机进行，真实原机标识仅在内存中作为比对模式，不写入仓库、发布包或本文。

## 已执行

- 对仓库全部文本文件扫描：原机 SMBIOS 标识、IPv4、邮箱、Unix/Windows 用户目录、常见 GitHub/Google 令牌与明文凭据赋值。结果：未发现。
- 对 R64 发布 ZIP 解压后的 **157 个文件逐个字节扫描**：未发现原机 `SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM`。
- 对最终分享发布 ZIP 解压后的 **127 个文件逐个字节扫描**：未发现原机上述四项标识。
- R64 的 `PlatformInfo → Generic` 四项已替换为随机示例，与分享版最终包的示例体系一致；其余配置字段与 R64 基准逐项相等。
- 两个 ZIP 均通过 CRC/逐成员回读；两个最终 `config.plist` 均通过 OpenCore `ocvalidate` 1.0.9（该程序注明兼容 1.0.9）。最终分享包另沿用原 U 盘文档记录的 1.0.8 校验结果。
- 未将真实 Wi‑Fi SSID/密码、日志、panic、Windows EFI、用户目录、Apple 标识写入发布资产或仓库文本。

## 发布资产 SHA‑256

> GitHub 网页单文件上传限制约 25 MB；Releases 中每个逻辑发布 ZIP 分为 `.zip.001`（20,000,000 字节）与 `.zip.002`（余下字节）两卷。下表是**拼接后的完整 ZIP** 的哈希；四卷各自 SHA‑256 见仓库 `PARTS.sha256`，拼接后校验必须与下表一致。

| 文件 | 字节数 | SHA‑256 |
|---|---:|---|
| `G733CW-R64-installer-EFI.zip` | 32,540,636 | `7e87021a1d2b347eec82301fbe6ddbb2fb9b2d72ca643b87fb45ef4aca2a7e52` |
| `G733CW-post-driver-share-EFI.zip` | 33,749,670 | `56e25d0b0803b83f86547c5801f40eec27a8189ced88f6c8e21075a1e4d27ccf` |

## 脱敏配置（ZIP 内 `EFI/OC/config.plist`）

- R64：102,178 字节，SHA‑256 `cc7854d3bb44deb043f75c94112bb1117b51357acc96510a26f0e2914563b2d1`（plistlib XML 正规化后字节数与原始不同，字段等价）。
- 最终分享版：96,366 字节，SHA‑256 `ae6327ca04976eb77e9eb1e6dc94ff0eae77b0c9a9b79b48f2cbf8d79f4ad3f3`。

## 重要边界

随机示例标识只保证格式可用和不再等于原机，不保证未被 Apple 数据库使用；用户必须生成自己的标识。隐私扫描不能证明所有第三方二进制均无作者个人元数据；本仓库只针对本机私有标识、凭据、日志与用户路径审计。若发现遗漏，请通过 Issue 联系删除或替换。
