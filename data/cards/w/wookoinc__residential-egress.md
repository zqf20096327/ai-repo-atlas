# wookoinc/residential-egress

⭐ 18 · Python · MIT · 推送 2026-09-28 · [GitHub](https://github.com/wookoinc/residential-egress) · 组织维护 · 中文 README

**自建住宅网络出口的脚本工具集：海外住宅 IP 随身可用**

面向在海外有住宅宽带、想回国时使用自有住宅 IP 的用户：提供交互式安装向导、分角色（客户端/VPS/住宅 Mac）安装脚本、非交互 init 命令与出口验收命令。链路为客户端经 VPS（HY2 默认/Reality 备用）通过 WireGuard 回程到海外常在线 Mac 的住宅 IP；住宅端主动连接 VPS，无需路由器端口映射。首版仅支持 macOS 住宅设备与全新安装，不迁移已有 sing-box/WireGuard，不含现成节点与凭据，密钥本地生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 分角色安装脚本与非交互式 setup.sh init 命令
- 住宅端主动回连 VPS，NAT/CGNAT 后无需端口映射
- manage.py verify 出口验收：验证实际返回住宅 IP 并捕获代理链
- 提供 AI Skill 供 Codex/Claude Code 按 SKILL.md 协助部署

## 适用场景

- 回国时通过自有住宅 IP 访问互联网服务
- 减少对第三方 VPN 订阅和共享节点的依赖
- 让 AI Agent 按文档代为完成三端部署

## 场景标签

 · 领域:网络工具/自建代理

## 证据(README 行号)

> L7: 不熟悉网络配置也可以开始：**把这个仓库的 URL 交给一个能够操作终端的 AI Agent，让它按文档检查条件、生成配置并协助安装。** 项目提供交互式向导、分角色安装脚本、可执行的验收命令和 AI Skill。
> L47: 首版只做全新安装，不自动迁移已有 sing-box / WireGuard。遇到已有路径、接口、端口或网段冲突会停止；请更换参数或使用干净机器。Windows/Linux 客户端、Linux 住宅节点尚未提供安装器。

## 星数曲线

```mermaid
xychart-beta
    title "wookoinc/residential-egress 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 13 --> 19
    line [14, 16, 17, 18, 18]
```

2026-12-21 14 → 2026-12-29 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3ab8a24ef3ba` · [字段定义](../../DATASET.md)*
