# StaysUp/agentbus

⭐ 278 · Go · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**给编码 agent 的跨厂商网关：统一记录每次模型调用与费用**

以 Go 编写的中间件，运行在既有编码 agent（Claude Code、Codex、Antigravity、OpenCode）与模型厂商之间，记录每一步的完整对话与开销。跨厂商 agent 可互相提问、派任务、互查产出。提供 Direct/Copy/Sandbox 三种模式：Copy 在项目副本中工作，经 Review/Apply 写回原目录；Sandbox 叠加权限规则。全部会话与密钥留在本机数据目录，cockpit 由 `agentbus up` 启动于浏览器。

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

- 跨厂商 agent 互操作：`ask_agent` 与 review_turn 互查
- 每次模型调用的完整请求、回复与费用记录
- Copy/Sandbox 模式：副本隔离 + 权限规则 + Review/Apply 写回
- Claude Code 可经 OpenRouter 切换到任意模型

## 适用场景

- 统一查看多个编码 agent 的调用与费用
- 让不同厂商的 agent 在同一会话中协作与互审
- 以副本加权限规则限制 agent 对项目目录的写入

## 场景标签

`LLM 可观测性` `模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L14: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L18: - **You see every model call** and what it cost: exactly what each model was sent, piece by piece,

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 13 --> 302
    line [37, 40, 59, 60, 62, 67, 71, 75, 77, 78, 81, 86, 89, 93, 95, 96, 238, 257, 267, 268, 271, 278, 278]
```

2026-11-12 37 → 2026-12-11 278（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5954bdf9d553` · [字段定义](../../DATASET.md)*
