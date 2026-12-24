# mindroom-ai/mindroom

⭐ 451 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**自托管的个人/团队 AI agent 聊天应用，接日历邮件文档等工具**

MindRoom 是一个开源（Apache 2.0）的 AI agent 平台：每个 agent 以 Matrix 真实用户形式存在，用户在 MindRoom Chat、其他 Matrix 客户端或经桥接的 Slack/Telegram/WhatsApp/Discord 中与其对话。agent 可接入 100+ 工具（邮件、日历、GitHub、任意 MCP 服务器），具备持久记忆（Mem0+ChromaDB）、知识库 RAG、多 agent 协作路由、定时任务与沙箱执行。支持本地或云端模型按 agent/房间路由，可整栈自托管，macOS 提供 brew 安装的原生应用，部署支持 Python、uvx 与 Kubernetes/Helm。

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

- 每个 agent 是 Matrix 上的真实用户，可经桥接进入 Slack/Telegram/WhatsApp/Discord
- 持久记忆（Mem0+ChromaDB）、自动知识图谱与知识库 RAG 索引本地文件夹/Git 仓库
- 按 agent/房间/线程路由模型，本地 Ollama 与云端模型混用
- 工具调用审批、容器沙箱执行与 Matrix Olm/Megolm 端到端加密

## 适用场景

- 用个人 agent 管理日历、待办、语音转写的提醒和笔记
- 让团队共享 agent 检索邮件、文档、工单和代码并起草邮件
- 在家庭实验室/智能家居场景中经审批执行运维操作
- 通过桥接在 Slack 等现有渠道中使用同一批 agent

## 场景标签

`AI 助手` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L21: MindRoom gives you a personal agent for your calendar, notes, trips, and homelab, and shared agents for your team's
> L22: Every agent is a real user on Matrix, the open chat standard, so you talk to it in MindRoom Chat, in any other Matr
> L97: Personal agents and shared team agents connect to 100+ tools, including email, calendar, Slack, Jira, GitHub, and a

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 366 --> 458
    line [373, 395, 405, 409, 410, 411, 414, 420, 422, 424, 426, 428, 429, 431, 432, 433, 436, 441, 442, 443, 444, 446, 448, 449, 451]
```

2026-11-25 373 → 2026-12-24 451（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6f73079ad284` · [字段定义](../../DATASET.md)*
