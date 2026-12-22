# StaysUp/agentbus

⭐ 787 · Go · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**为开发者统一代理多种编码 Agent 并记录每次模型调用与成本的中间件**

以 Go 编写的跨厂商中间件，运行用户已有的编码 Agent（Claude Code、Codex、Antigravity、OpenCode 或任意 OpenRouter 模型），位于 Agent 与模型厂商之间并记录每一步。提供跨 Agent 协作（会话内互相提问/派任务）、Direct/Copy/Sandbox 三种目录隔离模式、Review 与 Apply 审查写回机制，所有会话、调用与密钥保留在本机数据目录。安装需 macOS 或 Linux 且已有 claude/codex/agy/opencode 之一；暂不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨厂商 Agent 互调：Claude 可向 Codex 请求回答、任务或审查，结果回到同一会话
- 记录每次模型调用的完整内容与成本
- Direct/Copy/Sandbox 三模式隔离目录写入，改动经 Review/Apply 才落到代码
- cockpit 通过统一 API 暴露全部功能，Agent 自身可作为工具调用

## 适用场景

- 让多个厂商的编码 Agent 在同一会话中协作与互相审查
- 审计团队/个人使用各编码 Agent 的每次模型调用与开销
- 以 Copy/Sandbox 模式让多个 Agent 并行改代码而不直接污染原目录

## 场景标签

`编码 Agent` `LLM 可观测性` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L113: Everything the cockpit does goes through one API, and every agent gets it as a tool. An agent can

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 6 --> 858
    line [77, 78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787]
```

2026-11-23 77 → 2026-12-22 787（+710）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f6b74212b2eb` · [字段定义](../../DATASET.md)*
