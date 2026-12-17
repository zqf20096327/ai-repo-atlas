# StaysUp/agentbus

⭐ 769 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**给编码 agent 的跨厂商中间件：统一网关记录每次模型调用与成本**

以 Go 编写的本地网关服务，运行在 Claude Code、Codex、Antigravity、OpenCode 等现有编码 agent 与模型厂商之间，记录每一步：每次模型调用的完整请求、回复与费用。提供跨厂商 agent 互调（同一会话内提问、派任务、互检）、进行中消息投递、三种信任模式（Direct/Copy/Sandbox）以及 Review/Apply 变更管控。自带浏览器 Cockpit 与 OpenAPI 接口，数据全部留存在本机。要求 macOS 或 Linux，Windows 尚不支持；依赖已安装的 agent CLI 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨厂商 agent 互调：Claude 可请求 Codex 等任意厂商 agent 回答/执行/校验
- 记录每次模型调用的逐段请求、回复与成本
- Copy/Sandbox 模式：代码改动仅通过 Apply 写回，支持权限规则
- 全部功能经由统一 API，agent 自身可作为工具调用 AgentBus

## 适用场景

- 让不同厂商的编码 agent 在同一会话中协作与互相校验
- 审计团队/个人 agent 的每次模型调用与费用
- 在沙箱权限下运行不信任的 agent，改动需人工 Apply

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L14: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L21: - **You see every model call** and what it cost: exactly what each model was sent, piece by piece,

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 38 --> 303
    line [60, 62, 67, 71, 75, 77, 78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 281]
```

2026-11-18 60 → 2026-12-17 281（+221）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c3c75e1c1dc5` · [字段定义](../../DATASET.md)*
