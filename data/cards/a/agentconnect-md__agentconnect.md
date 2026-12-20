# agentconnect-md/agentconnect

⭐ 1,582 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/agentconnect-md/agentconnect) · [官网](https://www.agentconnect.md) · 组织维护

**多智能体协作平台：让 AI 代理接入团队的聊天与代码工作流**

开源自托管平台，将 Claude Code、Codex、DeepSeek 等 ACP 兼容代理接入 Slack、Teams、Telegram、微信等消息渠道以及 GitHub/GitLab/Linear 等工作系统，支持多代理共享会话、互相调用、角色与权限配置、记忆与知识共享。Jev 组件负责代理路由与模型选择；架构分 Daemon、Relay 与 Control Plane，消息流留在数据面。默认栈仅监听 127.0.0.1，以本地无鉴权模式供评估。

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

- 接入 Slack/Teams/Telegram/微信等消息平台与 GitHub/GitLab 等代码平台
- 多代理共享会话，代理可互相调用并保留记忆
- ACP 兼容运行时并列运行，逐代理配置运行时、模型、工具与沙箱
- Docker Compose 与官方 Helm Chart 两种部署方式

## 适用场景

- 在 Slack 或 Telegram 线程中让团队成员与多个 AI 代理协作处理支持工单
- 为 GitHub 拉取请求配置不同角色的自动化代码审查代理
- 通过定时任务或 webhook 启动代理执行例行运维
- 让代理跟踪上游仓库变更并准备更新供团队评审

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L59: AgentConnect is an open-source platform where teams and multiple AI agents work
> L64: for agent routing and model selection.
> L130: - **Stay in control.** Self-host the Apache-2.0 stack and keep agent execution

## 星数曲线

```mermaid
xychart-beta
    title "agentconnect-md/agentconnect 星数(近 20 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1546 --> 1586
    line [1549, 1550, 1552, 1554, 1556, 1557, 1558, 1562, 1565, 1571, 1572, 1574, 1573, 1578, 1582, 1583, 1577, 1579, 1582, 1582]
```

2026-11-21 1,549 → 2026-12-20 1,582（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f39462b78bc6` · [字段定义](../../DATASET.md)*
