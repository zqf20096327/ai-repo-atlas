# StaysUp/agentbus

⭐ 281 · Go · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 个人维护

**统一网关编排多家编码 agent 并记录每次模型调用与成本**

以 Go 编写的跨厂商中间件，运行用户已有的编码 agent（Claude Code、Codex、Antigravity、OpenCode 或 OpenRouter 模型），位于 agent 与模型厂商之间并记录每一步：每次模型调用的内容与成本。核心机制包括跨厂商 agent 互问与协作会话、Direct/Copy/Sandbox 三种信任模式（Copy/Sandbox 隔离写入、经 Review/Apply 落盘）、浏览器 Cockpit 与统一 API。数据与密钥保存在本机。当前不支持 Windows；需要已安装至少一个编码 agent 工具。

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

- 跨厂商 agent 互问：回答回到同一会话，地图实时显示调用关系
- 记录每次模型调用的完整请求、回复与成本
- Direct/Copy/Sandbox 模式：隔离副本、权限规则与 Review/Apply 流程
- 统一 API 供 agent 与脚本调用，含 OpenAPI 3.1 合约

## 适用场景

- 让 Claude Code 和 Codex 在同一会话中互相检查对方的工作
- 集中查看团队各 agent 的每次模型调用及其花费
- 让 agent 在隔离副本中改代码，经审查后再应用到项目
- 由协调 agent 通过 API 管理一队 agent 的任务分发

## 场景标签

`LLM 可观测性` `模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L14: OpenRouter model. It sits between them and the model vendors, and it records every step.

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 37 --> 303
    line [59, 60, 62, 67, 71, 75, 77, 78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 281]
```

2026-11-17 59 → 2026-12-16 281（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `de3b1d40bc6b` · [字段定义](../../DATASET.md)*
