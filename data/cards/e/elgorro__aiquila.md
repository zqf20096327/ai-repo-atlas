# elgorro/aiquila

⭐ 45 · PHP · MIT · 推送 2026-12-30 · [GitHub](https://github.com/elgorro/aiquila) · 个人维护

**让 AI 助手安全读写自托管 Nextcloud 数据的 MCP 服务器与应用**

AIquila 由三个可独立使用的组件组成：MCP 服务器提供 402 个工具、覆盖 47 个类别，向任意 MCP 兼容客户端暴露 Nextcloud 的文件、日历、任务、联系人、Talk、Deck、Mail 等数据；原生 Nextcloud 应用在 Nextcloud UI 内提供聊天、文本摘要改写、可保存重复运行的 Coworkers 任务以及项目级会话范围控制；另附单命令 Hetzner 云部署工具（含 Traefik、CrowdSec、TLS）。服务器本身不带模型，由管理员选择允许的 AI 提供商并可按用户/组限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 402 个工具、47 个类别，覆盖 Nextcloud 文件/日历/任务/联系人/Talk/Deck/Mail
- 原生 Nextcloud 应用内聊天、Coworkers 重复 AI 任务与项目范围会话
- 支持托管 API 与本地模型（Ollama/LM Studio/llama.cpp）多种提供商
- aiquila-hetzner 单命令部署生产环境（Traefik/CrowdSec/TLS/监控）

## 适用场景

- 让 Claude 等 MCP 客户端直接读写我的 Nextcloud 文件、日历和任务
- 在 Nextcloud 界面里对文档提问、摘要和改写文本
- 用自有硬件上的本地模型处理 Nextcloud 数据，数据不出服务器
- 在 Hetzner 云上一键部署带反向代理和防护的完整服务

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L16: **MCP Server** — A Model Context Protocol server that gives any MCP-compatible AI assistant secure access to your N
> L24: The Nextcloud app supports these providers for chat. Each user can pick a provider and model per conversation, with

## 星数曲线

```mermaid
xychart-beta
    title "elgorro/aiquila 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-15", "2026-12-25", "2026-12-27", "2027-01-01"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-12-03 41 → 2027-01-01 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b941ef7bf5ab` · [字段定义](../../DATASET.md)*
