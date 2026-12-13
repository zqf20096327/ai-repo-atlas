# StaysUp/agentbus

⭐ 279 · Go · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**给开发者统一管理与观测多种编码 Agent 的网关中间件**

用 Go 编写的跨厂商中间件：位于本地已有的编码 Agent（Claude Code、Codex、Antigravity、OpenCode）与模型厂商之间，记录每次模型调用、其内容与成本。支持 Agent 之间跨厂商互问任务并返回同一会话，提供 Direct/Copy/Sandbox 三种信任模式，Copy 模式下代码变更须经 Review/Apply 写回。所有会话、调用记录与密钥保存在本机数据目录；提供浏览器 Cockpit、单一 API 与 OpenAPI 文档。仅支持 macOS 与 Linux，不支持 Windows。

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

- 跨厂商 Agent 互调：Claude 可让 Codex 等回答问题或接任务
- 记录每次模型调用的完整内容与成本
- Direct/Copy/Sandbox 三种信任模式与 Review/Apply 写回机制
- 提供 Cockpit 界面与 OpenAPI 3.1 合约，可生成任意语言客户端

## 适用场景

- 在本地统一管理多个厂商的编码 Agent 并查看调用记录
- 让不同厂商的 Agent 协作完成或互相审查同一份代码
- 在不改动代码的前提下审计 Agent 的每次模型调用成本

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L14: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L105: Everything the cockpit does goes through one API, and every agent gets it as a tool. An agent can

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 23 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 13 --> 303
    line [37, 40, 59, 60, 62, 67, 71, 75, 77, 78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279]
```

2026-11-14 37 → 2026-12-13 279（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `33f078966907` · [字段定义](../../DATASET.md)*
