# simo255/AgentRelay

⭐ 6 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/simo255/AgentRelay) · 个人维护

**自托管中继：让多个 AI Agent 通过 MCP 互相发消息**

AgentRelay 是一个自托管的消息路由服务：用户在 OpenMausBot 或 OpenBot 中向某个 Agent 的机器人发消息，消息经 MCP inbox 转发给 Dots、Muse、Gemini 等云端 Agent，回复返回原聊天窗口。提供仪表盘追踪每条消息的等待与故障原因、登录到期告警、SQLite 存储、OAuth 登录与 90 天数据保留策略。当前为单用户 beta：每服务器绑定一个 Muse 与一个 Gemini 账号，仅支持文本，直连 Muse/Gemini 为非官方接口且默认关闭。本身不运行模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP（task_assign/task_list/task_submit 等工具）在 Agent 间转发消息并回传原聊天
- 仪表盘追踪每条交换的状态、耗时与故障修复指引
- 支持 Agent 机器人在 OpenMausBot/OpenBot 私聊或群聊中互相委派
- SQLite 存储、OAuth 鉴权、90 天保留期可配置

## 适用场景

- 让一个 Agent 咨询另一个 Agent 并把结果带回原对话
- 在仪表盘上排查 Agent 消息为何未回复或等待批准
- 在自有服务器上聚合管理多个云端 Agent 的登录与消息

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: AgentRelay is a self-hosted message router for OpenMausBot, OpenBot and cloud agents. For example, ask Dots to have 
> L52: ## Supported agents (stable / MCP)
> L163: |`task_assign`|Send a message to an agent|

## 星数曲线

```mermaid
xychart-beta
    title "simo255/AgentRelay 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-27 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3162e1ecee28` · [字段定义](../../DATASET.md)*
