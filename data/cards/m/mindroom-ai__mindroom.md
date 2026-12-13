# mindroom-ai/mindroom

⭐ 431 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**面向个人与团队的自托管 AI agent 聊天应用，接任意模型**

基于 Matrix 开放聊天协议的 AI agent 平台：每个 agent 是 Matrix 上的真实用户，可接入日历、邮件、笔记、GitHub、Slack 等 100+ 工具及任意 MCP 服务器，支持多 agent 协作编排、持久记忆（Mem0+ChromaDB）、知识库 RAG、语音转录、浏览器操控与定时任务。每个 agent 可独立选本地或云端模型，操作可配置审批。提供 uvx 运行、macOS 原生应用、托管版与 Kubernetes 部署。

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

- 每个 agent 是 Matrix 真实用户，可经桥接接入 Slack/Telegram/WhatsApp/Discord
- 持久记忆、自动技能学习与知识图谱（Mem0/Graphiti）
- 按 agent/房间/线程路由模型，敏感房间可走本地 Ollama
- 工具审批卡片、沙箱执行与端到端加密

## 适用场景

- 自托管一个能读写我的日历、邮件和文档的个人助手
- 让团队共享 agent 处理工单、周报和代码检索
- 用本地模型处理私人数据，云端模型处理难任务
- 通过语音消息让 agent 设提醒和日程

## 场景标签

`多智能体` `AI 助手` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI agents that know you and your work, in a chat app anyone can use.**
> L19: MindRoom gives you a personal agent for your calendar, notes, trips, and homelab, and shared agents for your team's
> L143: - **Model routing** — a different model per agent, room, or thread (`/model` and `/room_model`); route sensitive r

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 18 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 363 --> 437
    line [369, 370, 371, 372, 373, 395, 405, 409, 410, 411, 414, 420, 422, 424, 426, 428, 429, 431]
```

2026-11-14 369 → 2026-12-13 431（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3065da711ad8` · [字段定义](../../DATASET.md)*
