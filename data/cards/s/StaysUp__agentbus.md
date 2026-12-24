# StaysUp/agentbus

⭐ 794 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**编码 Agent 的跨厂商中间件：统一网关记录每次模型调用与成本**

运行用户已有的编码 Agent（Claude Code、Codex、Antigravity、OpenCode 或任意 OpenRouter 模型），位于它们与模型厂商之间，记录每一步、每次模型调用及其成本。Agent 之间可互相提问、交接任务、互检工作，地图实时展示调用关系。提供 Direct/Copy/Sandbox 三种信任模式，Copy/Sandbox 模式下代码改动须经 Review 与 Apply 才落到原目录；全部会话、调用记录与密钥保留在本机数据目录。以 Go 编写的二进制分发，含浏览器 Cockpit 与 OpenAPI 契约。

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

- 跨厂商 Agent 互调：一个 Agent 可向其他厂商 Agent 提问、派任务或请其复核
- 记录每次模型调用的完整请求、回复与成本
- Copy/Sandbox 模式：改动仅写入副本，经 Review/Apply 才进入原代码
- OpenAPI 3.1 自描述 API，Agent 也可将其作为工具操作 AgentBus

## 适用场景

- 在一处集中查看多个编码 Agent 的调用与花费
- 让 Claude 与 Codex 在同一会话中协作互检
- 以副本+审核机制限制 Agent 对代码目录的直接修改

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L25: - **You see every model call** and what it cost: exactly what each model was sent, piece by piece,

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7 --> 865
    line [78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794]
```

2026-11-25 78 → 2026-12-24 794（+716）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2c795528ec3d` · [字段定义](../../DATASET.md)*
