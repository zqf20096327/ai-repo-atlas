# agentconnect-md/agentconnect

⭐ 1,583 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/agentconnect-md/agentconnect) · [官网](https://www.agentconnect.md) · 组织维护 · 中文 README

**多智能体协作平台：让 AI 代理随团队在聊天与代码平台中协同工作**

开源多代理平台，把 Claude Code、Codex、DeepSeek 等 ACP 兼容代理接入团队已有的 Slack、Teams、Telegram、GitHub 等会话与工作流。核心机制：为每个代理配置角色、运行时、模型、工作区、工具与沙箱策略；代理可互相调用并保留记忆；由 Jev 组件负责代理路由、会话决策与模型选择；架构分 Daemon、Relay、Control Plane 三层，支持 Docker Compose 与 Helm/Kubernetes 自托管，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 ACP 兼容代理接入 Slack/Teams/GitHub 等 25 种消息与代码平台
- 每个代理可独立配置运行时、模型、工作区、工具与权限边界
- Jev 提供 Decisions 机制：路由会话、选择评审代理与运行时/模型
- Daemon/Relay/Control Plane 三层架构，代理执行留在自托管环境

## 适用场景

- 让多个 AI 代理和团队成员在同一个会话里协作分诊 issue
- 按角色配置多个代理对 GitHub PR 做定制化代码评审
- 从定时任务或 webhook 触发例行运维并让异常进入共享会话
- 通过代理自动跟进上游变更并维护私有 fork

## 场景标签

`多智能体` `编码 Agent` `代码审查` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L59: AgentConnect is an open-source platform where teams and multiple AI agents work
> L64: for agent routing and model selection.
> L130: - **Stay in control.** Self-host the Apache-2.0 stack and keep agent execution

## 星数曲线

```mermaid
xychart-beta
    title "agentconnect-md/agentconnect 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 1549 --> 1586
    line [1552, 1554, 1556, 1557, 1558, 1562, 1565, 1571, 1572, 1574, 1573, 1578, 1582, 1583, 1577, 1579, 1582, 1583]
```

2026-11-24 1,552 → 2026-12-23 1,583（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `db5de663e7b7` · [字段定义](../../DATASET.md)*
