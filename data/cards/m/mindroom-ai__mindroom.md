# mindroom-ai/mindroom

⭐ 428 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**基于 Matrix 的自托管 AI Agent 聊天应用**

以 Matrix 开放聊天协议为基础的 Agent 平台：每个 Agent 是 Matrix 上的真实用户，可接入日历、邮件、文档、GitHub 等 100+ 工具与任意 MCP 服务器。支持多 Agent 编排、持久记忆（Mem0 + ChromaDB）、知识库 RAG、交互式画布、工具调用审批、语音转录与定时任务。每个 Agent 可绑定不同模型，本地或云端均可；提供 uvx 运行、macOS 原生应用与 Helm/Kubernetes 部署路径，可全栈自托管或使用托管版。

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

- 每个 Agent 是 Matrix 真实用户，可经桥接接入 Slack/Telegram/WhatsApp/Discord
- 100+ 工具集成与任意 MCP 服务器，支持工具调用审批与沙箱执行
- 持久记忆（Mem0 + ChromaDB）、自动技能学习与知识图谱
- 按 Agent/房间/线程的模型路由，本地 Ollama 与云模型混用

## 适用场景

- 让个人 Agent 管理日历、提醒、笔记和家庭实验室
- 团队共享 Agent 处理邮件分类、周报起草与跨文档检索
- 通过桥接在已有聊天工具中与自托管 Agent 对话

## 场景标签

`聊天机器人` `多智能体` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L19: MindRoom gives you a personal agent for your calendar, notes, trips, and homelab, and shared agents for your team's
> L20: Every agent is a real user on Matrix, the open chat standard, so you talk to it in MindRoom Chat, in any other Matr

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 362 --> 434
    line [368, 369, 370, 371, 372, 373, 395, 405, 409, 410, 411, 414, 420, 422, 424, 426, 428, 428]
```

2026-11-12 368 → 2026-12-11 428（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d4c18e32d23d` · [字段定义](../../DATASET.md)*
