# alfredfrancis/ai-chatbot-framework

⭐ 2,195 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管团队 AI 助手：每人一个带沙盒电脑、文件与定时任务的 agent**

自托管的多用户 AI agent 平台，为团队每人提供一个带持久工作区、技能、应用连接与定时任务的专属助手。Agent 循环含四个工具（read/write/edit/bash）、子代理并行、上下文压缩与执行中插话；用户在 Docker 沙盒中运行命令与本地 MCP 服务器。文件式记忆（context.md/memory.md）由 agent 每轮读取并自我更新。支持按用户设月度预算，后端为 PostgreSQL+Redis+Caddy，可横向扩展，提供 Docker Compose 与 Kubernetes Helm 部署路径。前身是意图/实体 NLU 聊天机器人构建器，版本 2 重构为 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每用户独立 Docker 沙盒（gVisor 隔离、持久 /workspace、资源限制）
- 支持 Claude/OpenAI/Grok/Ollama/vLLM/LiteLLM 等 LangChain 聊天提供方，可自带 key
- Agent Skills 格式技能系统，内置 11 个技能，可上传或由 agent 生成
- MCP 应用连接与 Linear/Notion/Jira 等一键接入；定时任务与个人应用生成

## 适用场景

- 给团队成员各自部署一个能读写文件、跑代码的私人助手
- 通过 MCP 连接 Notion/Jira/Stripe 等应用让 agent 代为操作
- 配置定时任务让 agent 在指定时间自动执行工作流
- 在自建服务器上按用户/公司设置月度模型用量预算

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L25: Most agent tools are built for developers. This one is built for people who just want work done: they type
> L32: - **Any model.** Claude by default; OpenAI, Grok (xAI), Kado (Managed Free), Ollama,
> L38: - **A private computer per user.** One Docker sandbox with a persistent `/workspace`, resource limits and

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2187 --> 2196
    line [2190, 2189, 2190, 2189, 2190, 2188, 2189, 2190, 2189, 2188, 2189, 2190, 2192, 2193, 2194, 2195, 2195]
```

2026-12-04 2,190 → 2027-01-02 2,195（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `34675d666ef8` · [字段定义](../../DATASET.md)*
