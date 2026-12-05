# mindroom-ai/mindroom

⭐ 422 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**为个人和团队提供知晓其工作的 AI agent 聊天应用，可自托管**

MindRoom 是一个开源（Apache 2.0）的 AI agent 平台：每个 agent 作为 Matrix 上的真实用户运行，可通过 MindRoom Chat、任意 Matrix 客户端或经桥接的 Slack/Telegram/WhatsApp/Discord 与之对话。提供个人 agent（日历、笔记、行程、homelab）与团队共享 agent（邮件、文档、代码）。支持多 agent 编排、持久记忆（Mem0+ChromaDB）、RAG 知识库、知识图谱、100+ 工具与 MCP 服务器接入、浏览器操控、桌面桥接、定时任务与沙箱执行。每个 agent 可选不同模型（本地或云端），整栈可自托管或使用托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 以 Matrix 用户形式存在，经桥接可达 Slack/Telegram/WhatsApp/Discord
- 每个 agent 可配不同模型，敏感房间可路由到本地 Ollama
- 持久记忆（Mem0+ChromaDB）、知识库 RAG 与 Graphiti 知识图谱
- 100+ 工具集成与 MCP 服务器接入，含可接管的持久 Chromium 浏览器

## 适用场景

- 用语音或聊天管理日历、提醒、待办与家庭行程
- 团队共享 agent 跨邮件、聊天、文档、工单和代码检索并给出带出处的回答
- 通过 homelab/智能家居 agent 控制设备，敏感操作需人工批准
- 让 agent 定时生成晨报或周报摘要

## 场景标签

`聊天机器人` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L19: MindRoom gives you a personal agent for your calendar, notes, trips, and homelab, and shared agents for your team's
> L21: Pick a local model for your private life or a frontier model for hard problems, and self-host the whole stack or ru
> L96: Personal agents and shared team agents connect to 100+ tools, including email, calendar, Slack, Jira, GitHub, and a

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 340 --> 429
    line [354, 347, 361, 363, 365, 368, 369, 370, 371, 372, 373, 395, 405, 409, 410, 411, 414, 420, 422, 422]
```

2026-11-02 354 → 2026-12-05 422（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `6c61f5605b5f` · [字段定义](../../DATASET.md)*
