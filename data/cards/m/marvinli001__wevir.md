# marvinli001/wevir

⭐ 14 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/marvinli001/wevir) · [官网](https://wevir.si) · 个人维护 · 中文 README

**面向 AI coding agent 的本地优先桌面工作区**

开源、本地优先的 agent 工作区，可在同一会话中并排运行 Codex、Claude Code、OpenCode 等编码 agent，并通过内置模型网关将请求转换为 OpenAI Responses、Chat Completions 或 Anthropic Messages 格式，接入多家云端与本地模型。本地 Host 持有会话时间线、密钥与数据，支持引擎/模型/账号切换时保持会话上下文、项目记忆跨引擎共享、二次只读评审、每回合检查与审批、以及手机端远程审批。提供桌面应用、CLI、Web 与手机客户端。订阅类来源依赖各厂商客户端，部分平台构建处于 Beta 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一会话跨引擎/模型/账号切换，附带 handoff 简报机制
- 网关转换 OpenAI Responses/Chat Completions/Anthropic Messages，含推理与工具调用
- 项目与全局记忆被所有引擎读取，带修订历史与冲突检测
- 每回合检查点、diff 审阅、沙箱外命令需审批，密钥不经手 agent 进程

## 适用场景

- 在一个桌面工作区里并排使用 Codex、Claude Code 等编码 agent
- 订阅用量达到上限时把当前回合切换到另一模型继续
- 在手机上查看会话进度并处理 agent 的执行审批
- 让第二个模型对当前改动做只读的独立评审

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Wevir is an open-source, local-first agent workspace that runs Codex, Claude Code, and other coding agents side b
> L21: A local Host owns the session timeline, the model gateway, every engine, and the data on your machine. Because thes
> L32: - **Model per task, not per app.** The open-source Codex agent runtime runs locally; Wevir's gateway translates its

## 星数曲线

```mermaid
xychart-beta
    title "marvinli001/wevir 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-30"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-01 10 → 2026-12-30 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `613fc132530a` · [字段定义](../../DATASET.md)*
