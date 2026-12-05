# mindroom-ai/mindroom

⭐ 422 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**面向个人与团队的自托管 AI agent 聊天应用**

MindRoom 是一个开源的多 agent 聊天平台：每个 agent 以 Matrix 上的真实用户身份存在，用户通过 MindRoom Chat、其他 Matrix 客户端或经桥接的 Slack/Telegram/WhatsApp/Discord 与之对话。agent 可接入 100+ 工具与 MCP 服务器，支持多 agent 协作、持久记忆（Mem0+ChromaDB）、知识库 RAG、交互画布、工具审批、沙箱执行与定时任务；每个 agent/房间可指定不同模型，含本地模型路由。支持 uvx 命令行、macOS 原生应用、Helm/Kubernetes 部署及托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 以 Matrix 用户身份接入聊天，支持多平台桥接与端到端加密
- 100+ 工具集成、任意 MCP 服务器、持久 Chromium 浏览器与桌面桥接
- 持久记忆、自动技能学习、知识图谱与知识库 RAG
- 按 agent/房间/线程的模型路由，可将敏感房间路由到本地 Ollama

## 适用场景

- 用语音和聊天管理个人日历、待办、笔记与行程
- 团队共享 agent 处理邮件分诊、状态汇总与文档检索
- 本地模型运行私人 agent，数据不出自托管环境
- 经桌面桥接让服务器上的 agent 操作本地电脑的文件与应用

## 场景标签

`聊天机器人` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI agents that know you and your work, in a chat app anyone can use.**
> L19: MindRoom gives you a personal agent for your calendar, notes, trips, and homelab, and shared agents for your team's
> L118: - **Multi-agent orchestration** — define specialist agents and teams in `config.yaml` or the dashboard; built-in r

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `df3b24623de5` · [字段定义](../../DATASET.md)*
