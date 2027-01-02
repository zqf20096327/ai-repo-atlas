# elgorro/aiquila

⭐ 45 · PHP · MIT · 推送 2027-01-01 · [GitHub](https://github.com/elgorro/aiquila) · 个人维护

**为自托管 Nextcloud 提供 MCP 接入与内置 AI 应用的工具**

AIquila 由三个可独立使用的组件组成：一个暴露 402 个工具、覆盖 47 类 Nextcloud 功能（文件、日历、任务、联系人、Talk、Deck、Mail 等）的 MCP 服务器；一个嵌入 Nextcloud UI 的原生应用，提供文档对话、文本改写、Coworkers 可复用 AI 任务与项目范围会话；以及一条命令在 Hetzner Cloud 部署完整服务器（含 Traefik、CrowdSec、TLS）的工具。数据留在用户自己的服务器上，管理员可按用户/组限制可用模型提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 402 个工具、47 个类别，覆盖 Nextcloud 文件/日历/任务/邮件等
- 原生 Nextcloud 应用支持聊天、Coworkers 与按 Project 限定可见文件夹
- 支持多家 AI 提供方，管理员可按用户或组限制
- aiquila-hetzner 单命令部署，含 Traefik、CrowdSec 与 TLS

## 适用场景

- 让 AI 助手直接读写自托管 Nextcloud 中的文件、任务与日历
- 在 Nextcloud UI 内对文档进行对话与摘要改写
- 在 Hetzner Cloud 一键部署私有 AI 服务器
- 通过本地运行时让数据完全不离开自有基础设施

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: AIquila brings AI to your self-hosted Nextcloud. Instead of keeping your files, notes, tasks and recipes locked ins
> L16: **MCP Server** — A Model Context Protocol server that gives any MCP-compatible AI assistant secure access to your N
> L18: **Nextcloud App** — A native Nextcloud application that brings AI directly into the Nextcloud UI. Chat about your d

## 星数曲线

```mermaid
xychart-beta
    title "elgorro/aiquila 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-15", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-12-04 41 → 2027-01-02 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5e54a7e2895f` · [字段定义](../../DATASET.md)*
