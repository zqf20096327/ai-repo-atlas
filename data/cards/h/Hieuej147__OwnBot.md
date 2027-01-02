# Hieuej147/OwnBot

⭐ 4 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Hieuej147/OwnBot) · 个人维护

**自托管 AI bot 平台：多运行时托管、策略管控与协作聊天**

自托管的 web 应用，用于承载个人或团队的多个 bot：每个 bot 可配置指令与运行时，支持 Provider CLI（在隔离 Docker 计算机中运行）、外部 AG-UI agent 端点与模型 API 三种方式。会话、记忆、运行事件存于 Postgres；工具调用经 govern() 策略与审计，支持审批规则、例行任务（cron）、MCP/Composio 工具接入、Slack/Teams 消息接入，以及成员角色与共享管理。当前处于 Alpha 阶段。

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

- 三种 bot 运行时：Provider CLI、外部 AG-UI agent、模型 API
- 工具调用经 govern() 策略检查与审计，支持审批与 always_allow 规则
- Docker supervisor 提供带浏览器、shell 与桌面的隔离计算机
- 记忆、技能修订、群组记忆与例行计划（cron）支持

## 适用场景

- 自托管一个多 bot 平台，给团队成员分配不同 bot
- 让编码 agent 在隔离 Docker 环境中运行并接受审批管控
- 通过 MCP 或 Composio 给 bot 接入外部工具
- 用 Slack 或 Teams 收发消息触发 bot 任务

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L11: OwnBot is a web app and a host for your bots. Give each bot instructions, select a runtime, and start a conversatio
> L15: |Provider CLI|Install a pinned provider through the supervisor. The CLI runs inside an isolated Docker computer.|
> L21: The API checks who can use the bot or thread and admits the turn. A worker runs it and records the stream. The brow

## 星数曲线

```mermaid
xychart-beta
    title "Hieuej147/OwnBot 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5e5bef4340cd` · [字段定义](../../DATASET.md)*
