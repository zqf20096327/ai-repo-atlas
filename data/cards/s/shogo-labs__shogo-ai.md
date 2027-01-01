# shogo-labs/shogo-ai

⭐ 406 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/shogo-labs/shogo-ai) · [官网](https://shogo.ai) · 组织维护

**面向开发团队的开源 AI agent 构建与运行平台**

TypeScript monorepo 平台，将 Hono API、Expo 客户端、agent 运行时、项目运行时与开发者 SDK 组合为一体。用户以对话描述 agent，系统将其转为常驻进程：接入工具、定时心跳主动执行任务、在自建 canvas 上渲染结果。agent 配置以 Markdown 工作区文件定义，支持 Composio/MCP 集成、模型路由、持久记忆与检查点。SDK 与客户端为 MIT，服务器组件为 AGPL-3.0，Shogo Cloud 为专有服务；本地运行需 Bun、Node.js、Docker 及 Postgres/Redis/MinIO。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聊天配置 agent：AGENTS.md/SOUL.md/HEARTBEAT.md/skills/ 工作区文件驱动
- 定时心跳机制使 agent 主动执行监控、分诊、摘要等任务
- Composio 与 MCP 集成数百种工具，覆盖 Slack/Telegram/Discord 通道
- Expo 端 web/iOS/Android/桌面客户端与 MIT 许可的 @shogo-ai/* SDK

## 适用场景

- 让 agent 定时监控仓库、分诊工单、发送摘要
- 自托管一套 agent 平台接入内部工具与系统
- 基于 SDK 构建自己的 agentic 产品

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Shogo is an open-source platform for building AI agents that do real work:
> L9: Shogo combines a Hono API, Expo-based clients, agent runtimes, project
> L10: runtimes, and a developer SDK into one platform for building and operating
> L40: orchestration stack first.

## 星数曲线

```mermaid
xychart-beta
    title "shogo-labs/shogo-ai 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 0 --> 447
    line [21, 22, 366, 407, 408, 409, 408, 407, 408, 409, 408, 406, 406]
```

2026-12-03 21 → 2027-01-01 406（+385）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `dfd8b85e59cd` · [字段定义](../../DATASET.md)*
