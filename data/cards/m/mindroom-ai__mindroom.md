# mindroom-ai/mindroom

⭐ 446 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**个人与团队 AI agent 聊天应用：本地/云模型自托管运行**

基于 Matrix 开放聊天标准的 AI agent 平台：每个 agent 是 Matrix 上的真实用户，可在 MindRoom Chat 或任意 Matrix 客户端中对话，也可经桥接接入 Slack、Telegram、WhatsApp、Discord。agent 连接 100+ 工具（邮件、日历、GitHub、任意 MCP 服务器），支持多 agent 协作路由、持久记忆（Mem0 + ChromaDB）、知识库 RAG、交互式画布、工具审批与沙箱执行。模型按 agent/房间路由到本地或云端，Apache 2.0 开源，可自托管整栈或仅跑 agent。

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

- 每个 agent 是 Matrix 真实用户，跨客户端与桥接渠道可达
- 100+ 工具集成与任意 MCP 服务器接入，桌面桥接可远程操控本机
- 持久记忆、自动技能学习与 Graphiti 知识图谱
- 按 agent/房间/线程路由模型，本地 Ollama 与云模型混用

## 适用场景

- 用本地模型管理私人日程、笔记与智能家居
- 团队共享 agent 处理邮件、工单与代码检索
- 通过语音消息创建提醒与定时任务简报
- 让两个 agent 自动协商会议时间

## 场景标签

`多智能体` `AI 助手` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: MindRoom gives you a personal agent for your calendar, notes, trips, and homelab, and shared agents for your team's
> L97: Personal agents and shared team agents connect to 100+ tools, including email, calendar, Slack, Jira, GitHub, and a
> L144: - **Model routing** — a different model per agent, room, or thread (`/model` and `/room_model`); route sensitive r

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 365 --> 453
    line [372, 373, 395, 405, 409, 410, 411, 414, 420, 422, 424, 426, 428, 429, 431, 432, 433, 436, 441, 442, 443, 444, 446]
```

2026-11-22 372 → 2026-12-21 446（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a5a82bd55ed7` · [字段定义](../../DATASET.md)*
