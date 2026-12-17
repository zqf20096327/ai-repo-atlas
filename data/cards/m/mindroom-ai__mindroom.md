# mindroom-ai/mindroom

⭐ 442 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**个人与团队的多智能体助手：接入日历、邮件、文档并可靠操作**

基于 Matrix 开放聊天标准的智能体平台：每个 agent 是 Matrix 上的真实用户，可在 MindRoom Chat 或其他客户端及经桥接的 Slack/Telegram/WhatsApp/Discord 中对话。核心机制包括 config.yaml 或仪表盘定义的专家 agent 与团队路由、持久记忆（Mem0 + ChromaDB）、知识库 RAG 索引、100+ 工具集成与任意 MCP 服务器、带审批的 shell/浏览器操作、本地或云模型按 agent 路由。可用 uvx 运行、macOS 原生应用、Hosted 服务或 Helm 部署到 Kubernetes。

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

- 每个 agent 是 Matrix 真实用户，经桥接可达 Slack/Telegram/WhatsApp/Discord
- 多 agent 协作路由、持久记忆（Mem0 + ChromaDB）与自动知识图谱
- 100+ 工具集成、MCP 网关、可接管的真实浏览器与桌面桥接
- 逐操作审批卡片、沙箱执行与 Matrix 端到端加密

## 适用场景

- 语音管理个人日历、提醒、笔记与待办清单
- 团队跨邮件、文档、工单和代码搜索并生成状态报告
- 通过审批机制让 agent 安全照看 homelab 与智能家居
- 在自托管环境下按房间将敏感对话路由到本地模型

## 场景标签

`多智能体` `RAG` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI agents that know you and your work, in a chat app anyone can use.**
> L20: Every agent is a real user on Matrix, the open chat standard, so you talk to it in MindRoom Chat, in any other Matr
> L118: - **Multi-agent orchestration** — define specialist agents and teams in `config.yaml` or the dashboard; built-in r

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 363 --> 448
    line [370, 371, 372, 373, 395, 405, 409, 410, 411, 414, 420, 422, 424, 426, 428, 429, 431, 432, 433, 436, 441]
```

2026-11-18 370 → 2026-12-17 441（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `7329e38f1cb0` · [字段定义](../../DATASET.md)*
