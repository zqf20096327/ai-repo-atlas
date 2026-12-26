# agentconnect-md/agentconnect

⭐ 1,584 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/agentconnect-md/agentconnect) · [官网](https://www.agentconnect.md) · 组织维护 · 中文 README

**让多 AI agent 在团队 IM 与代码平台上协作的开源平台**

开源多 agent 协作平台：把 Claude Code、Codex、DeepSeek 等 ACP 兼容运行时接入 Slack、Teams、Telegram、微信、Lark 等消息渠道，以及 GitHub、GitLab、Azure DevOps 等代码平台，人 agent 在共享会话中协同。各 agent 可配置独立运行时、模型、工具、沙箱与权限，通过 Jev 做路由与模型选择，支持记忆、知识发布、定时/webhook 触发。核心 Apache-2.0，可自托管，提供控制台管理 agent、会话、调度与守护进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Slack/Teams/Telegram/微信/Lark 等多平台与 GitHub/GitLab 等代码平台
- 支持任意 ACP 兼容运行时并存，可按任务独立配置运行时、模型、工具与沙箱
- Jev 负责 agent 路由与模型选择，可复用 Decisions 决定触发与路由
- Docker Compose 一键启动，官方 Helm chart 支持 Kubernetes 部署

## 适用场景

- 在共享会话里让多个 agent 分工处理 issue 分诊与修复
- 给新 PR 自动配置通用/架构/安全等多种审查 agent
- 从 webhook 或定时任务启动运维流程并保持人工决策可见
- 自托管管理团队全部 agent 的会话、调度与权限

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L59: AgentConnect is an open-source platform where teams and multiple AI agents work
> L64: for agent routing and model selection.
> L112:  other ACP-compatible runtime run side by side, and changing one does not

## 星数曲线

```mermaid
xychart-beta
    title "agentconnect-md/agentconnect 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1554 --> 1586
    line [1556, 1557, 1558, 1562, 1565, 1571, 1572, 1574, 1573, 1578, 1582, 1583, 1577, 1579, 1582, 1583, 1584, 1584]
```

2026-11-27 1,556 → 2026-12-26 1,584（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b4b7c46454a9` · [字段定义](../../DATASET.md)*
