# S5A3 V218 双版本客户端包

上游来源：[`Cec1c/ServerS5A3` 发布页](https://github.com/Cec1c/ServerS5A3/releases/tag/client-v218-public-dual-release-20261204)，发布锚点提交 `feae866618716712f47e6537b9fd76fe85726747`。镜像资产发布在 [`yuanqilei/s5a3-client`](https://github.com/yuanqilei/s5a3-client/releases/tag/client-v218-public-dual-release-20261204)。

## 两个包二选一

- **Pack A（无剑影）**：`DNF.exe`、`Script.pvf`、6 个 `ImagePacks2` NPK。
- **Pack B（含剑影）**：`DNF.exe`、`Script.pvf`、`audio.xml`、55 个 `ImagePacks2` NPK、5 个 `SoundPacks` NPK、21 个 Replay、3 个 Video。

两包共用同一份 Go 服务端程序；服务端按运行中的 `Script.pvf` 自动判定 `sword_ghost_enabled`。不要叠加安装 A/B，也不要混用两包的 EXE/PVF。B 切回 A 前，应从干净的 V217 基础副本覆盖，并先评估已有剑影角色的存档兼容性。

V218 包含剑影双版本原生兼容、V217 IME 兼容修复、冒险团成长胶囊方案 A 与客户端领取灰键修复。完整导入步骤、版本搭配、摘要见[上游发行说明](https://github.com/Cec1c/ServerS5A3/releases/tag/client-v218-public-dual-release-20261204)。不要据自动化验证推断游戏内实测已通过；实机验收依部署记录单独确认。

此目录只登记版本与来源；大体积 ZIP 不提交 Git，作为 GitHub Release 附件分发。真实 `profile.json` 和服务器凭据不随包公开。
