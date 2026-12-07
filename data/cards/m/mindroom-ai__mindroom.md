# mindroom-ai/mindroom

⭐ 424 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**面向个人与团队的自托管 AI agent 聊天应用，接入日历邮件文档等工具**

基于 Matrix 开放聊天协议的多 agent 平台：每个 agent 是 Matrix 上的真实用户，可在 MindRoom Chat 或其他 Matrix 客户端对话，也可通过桥接接入 Slack、Telegram、WhatsApp、Discord。Agent 可连接 100+ 工具与任意 MCP server，支持多 agent 协作、持久记忆（Mem0+ChromaDB）、RAG 知识库、知识图谱、浏览器操作、语音转录与定时任务。每个 agent 可选本地或云端模型，支持自托管或托管版，提供 uvx 命令行与 macOS 原生应用两种运行方式。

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

- 每个 agent 是 Matrix 真实用户，支持桥接到 Slack/Telegram/WhatsApp/Discord
- 100+ 工具集成与任意 MCP server，带工具调用审批与沙箱执行
- 持久记忆（Mem0+ChromaDB）、自动技能学习与 Graphiti 知识图谱
- 按 agent/房间/线程路由模型，本地 Ollama 与云模型可混用

## 适用场景

- 让个人 agent 管理日历、提醒、笔记并处理语音消息
- 团队共享 agent 检索邮件、文档、工单和代码并起草周报
- 通过桌面桥接让远程服务器上的 agent 操作自己电脑上的应用
- 用定时任务让 agent 按计划发布状态简报

## 场景标签

`多智能体` `聊天机器人` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L20: Every agent is a real user on Matrix, the open chat standard, so you talk to it in MindRoom Chat, in any other Matr
> L118: - **Multi-agent orchestration** — define specialist agents and teams in `config.yaml` or the dashboard; built-in r
> L143: - **Model routing** — a different model per agent, room, or thread (`/model` and `/room_model`); route sensitive r

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 340 --> 431
    line [347, 361, 363, 365, 368, 369, 370, 371, 372, 373, 395, 405, 409, 410, 411, 414, 420, 422, 424, 424]
```

2026-11-07 347 → 2026-12-07 424（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `aa5d638baf1b` · [字段定义](../../DATASET.md)*
