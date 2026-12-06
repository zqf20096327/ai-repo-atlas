# alfredfrancis/ai-chatbot-framework

⭐ 2,189 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管团队 AI agent：每人一个带私有沙盒电脑与技能的助手**

自托管的 AI agent 平台，面向团队中每个成员提供独立助手：每人拥有一个 Docker 沙盒工作区（文件、代码执行）、可编辑的记忆文件、Agent Skills 格式的技能、MCP 应用连接与定时任务。agent 循环含四个工具、并行工具调用、上下文压缩与 steering；支持子 agent 并行。模型可插拔（默认 Claude，可配 OpenAI/Ollama 等），用户可自带 key。部署基于 Docker Compose/Caddy/PostgreSQL/Redis，提供 Helm chart 与 Kubernetes 沙盒模式，含成员角色、邀请、月度预算与沙盒安全机制（gVisor、egress 防火墙）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每用户独立 Docker 沙盒工作区，gVisor 隔离与出站防火墙
- Agent Skills 开放格式，内置 11 个技能，支持自建
- 文件化记忆（context.md/memory.md）与后台自动更新
- Agent Client Protocol over WebSocket，编辑器与应用可接入

## 适用场景

- 团队自托管统一的 AI 助手，成员数据互相隔离
- 让 agent 读写文件、运行代码并连接 Linear/Notion/Jira 等应用
- 设置定时任务让 agent 在指定时间自动执行提示

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A self-hosted AI agent for everyone on your team.
> L25: Most agent tools are built for developers. This one is built for people who just want work done: they type
> L37: - **A small, fast agent loop.** Four tools (`read`, `write`, `edit`, `bash`), parallel tool calls,

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2163 --> 2192
    line [2169, 2165, 2166, 2167, 2168, 2182, 2183, 2185, 2186, 2188, 2187, 2188, 2189, 2190, 2189, 2189]
```

2026-11-06 2,169 → 2026-12-06 2,189（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d3ee5903198e` · [字段定义](../../DATASET.md)*
