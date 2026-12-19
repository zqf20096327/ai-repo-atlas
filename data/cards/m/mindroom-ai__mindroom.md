# mindroom-ai/mindroom

⭐ 444 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**为个人与团队提供接入日历邮件文档的 AI Agent 聊天应用**

MindRoom 是一个开源 AI Agent 平台，以 Matrix 协议为基础：每个 Agent 是 Matrix 上的真实用户，可通过桥接接入 Slack、Telegram、WhatsApp、Discord。支持按 Agent/房间/线程配置本地或云端模型，提供持久记忆（Mem0+ChromaDB）、知识库 RAG、多 Agent 协作、工具审批、沙箱执行、语音转录、定时任务与可复用技能学习。可自托管整个栈或仅跑 Agent，也提供托管版。Apache 2.0 许可。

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

- Agent 即 Matrix 用户，通过桥接出现在 Slack/Telegram/WhatsApp/Discord
- 每 Agent/房间/线程可指定本地或云端模型（含 Ollama 路由）
- 100+ 工具集成、MCP 服务器接入、可交互式 canvas 与审批机制
- 持久记忆、知识图谱与 RAG 知识库（Git 仓库索引）

## 适用场景

- 用个人 Agent 管理日历、提醒、行程与笔记
- 团队共享 Agent 处理邮件分诊、周报与跨文档检索
- 通过桥接在 Slack/Telegram 里与自己的 Agent 对话
- 在家庭实验室/智能家居场景执行需审批的操作

## 场景标签

`AI 助手` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI agents that know you and your work, in a chat app anyone can use.**
> L19: MindRoom gives you a personal agent for your calendar, notes, trips, and homelab, and shared agents for your team's
> L118: - **Multi-agent orchestration** — define specialist agents and teams in `config.yaml` or the dashboard; built-in r

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 363 --> 450
    line [370, 371, 372, 373, 395, 405, 409, 410, 411, 414, 420, 422, 424, 426, 428, 429, 431, 432, 433, 436, 441, 442, 443]
```

2026-11-20 370 → 2026-12-19 443（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb5cc87565cd` · [字段定义](../../DATASET.md)*
