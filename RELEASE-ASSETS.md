# Release 资产登记（二进制不入库）

本文件登记**必须**随 Release 上传的二进制及其摘要；仓库内 `SHA256SUMS.txt` 只覆盖仓库里实际存在的文本文件。

| 资产 | 字节数 | SHA-256 | 归属 Release |
|---|---|---|---|
| `ServerS5A3-V218-PackA-NoSwordGhost-20261204.zip` | 156,568,903 | `d474934962fe215018545d6b4a8493efbcd4b8ef23a46089b8f874fa1ed735e6` | `client-v218-public-dual-release-20261204`（无剑影） |
| `ServerS5A3-V218-PackB-WithSwordGhost-20261204.zip` | 984,879,034 | `b3cc511912cdade90197e6d10bc367c5fd8de5761c37dfe3dec1900de1fa8564` | 同上（含剑影） |
| `SHA256SUMS.txt`（V218 Release 附件） | 1,169 | `ad0793a019fab92a7774c70446e197cf81f02a59afa75ff86545ba56394f056d` | 同上 |
| `Script.pvf` | 128,720,006 | `664829766ab016ad6935370281bb24820e40990a6db4d607607aa67b49d8da4b` | `client-v216-20261119` |
| `client-v216-selected-feedback-20261117.zip` | 36.4 MB | `e5bc8b0a7cc8854a9182757aae590ef0c6832dcf5a7b46cd62670b7f7c81785e` | 同上 |
| `PurpleMagic-1.0.16.exe` | 23,832,064 | `42e91426be92d2e9bf615f7a7316bed036af72f4d622358213e696fad69dbdbc` | 同上 |
| `client-v216-activity-npk-20261121.zip` | 1,171,594 | `bfc355eed84f5b86ff07bde8aceca3e453642b678f541860f5d98184a0c10596` | `client-v216-activity-npk-20261121`（补充预发行） |
| `profile.json` | — | `5ebc8e0a43b07efd049e5ca0bf0307902cd724a4b7f0fbe3c55b2ac7ea7ff6f0` | **不公开**，单独交付 |

> 上传后请把对应 Release 链接补进 README，并确认 `purplemagic-nexus/client/versions.json` 的
> `url` 与实际 Release 标签一致。

## 状态

- [x] V218 双版本：上游两份 ZIP 与 `SHA256SUMS.txt` 已核验摘要；镜像 Release 状态见 [V218 发布页](https://github.com/yuanqilei/s5a3-client/releases/tag/client-v218-public-dual-release-20261204)。
- [x] [`client-v216-20261119`](https://github.com/yuanqilei/s5a3-client/releases/tag/client-v216-20261119) 已创建并上传 3 个公开资产（2026-11-20）
- [x] [`client-v216-activity-npk-20261121`](https://github.com/yuanqilei/s5a3-client/releases/tag/client-v216-activity-npk-20261121) 补充 NPK 预发行，附件已上传（2026-11-21）
- [ ] `profile.json` 待私下交付（含服务器地址，禁止公开）
