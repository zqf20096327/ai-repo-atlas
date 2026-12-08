# StaysUp/agentbus

⭐ 271 · Go · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**统一网关集中管理多个编码 agent 及其模型调用与成本**

跨厂商的编码 agent 中间件：运行用户已有的 Claude Code、Codex、Antigravity、OpenCode 等工具，位于 agent 与模型厂商之间，记录每次模型调用、发送内容与成本。支持跨厂商 agent 在同一会话中互相提问、派任务与互检工作。提供 Direct/Copy/Sandbox 三种隔离模式，Copy 模式在独立副本中运行 agent、经 Review/Apply 写回原目录。本地运行，会话与密钥保存在本机数据目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录每次模型调用的完整内容与成本
- 跨厂商 agent 同会话互问、互检（ask_agent）
- Direct/Copy/Sandbox 三种隔离模式，Copy 默认经 Review/Apply 写回
- Claude Code 可经 OpenRouter 换用任意模型

## 适用场景

- 集中查看多个编码 agent 的模型调用记录与花费
- 让 Claude Code 与 Codex 在同一会话互相校验工作
- 在沙箱副本中运行 agent，审查后再应用到项目目录

## 场景标签

`LLM 可观测性` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L14: OpenRouter model. It sits between them and the model vendors, and it records every step.

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2 --> 292
    line [26, 37, 40, 59, 60, 62, 67, 71, 75, 77, 78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 268]
```

2026-11-10 26 → 2026-12-08 268（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c3b359039eaa` · [字段定义](../../DATASET.md)*
