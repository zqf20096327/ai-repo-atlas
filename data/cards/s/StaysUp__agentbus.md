# StaysUp/agentbus

⭐ 806 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 个人维护

**编码 agent 的跨厂商中间件网关：统一记录每次模型调用与成本**

以 Go 编写的网关/中间件，运行在用户已有的编码 agent（Claude Code、Codex、Antigravity、OpenCode 等 harness）与模型厂商之间：记录每次模型调用的完整内容与成本，允许不同厂商的 agent 在同一会话内互相提问、委派任务与交叉检查；支持定时/事件触发的自动化步骤、API key 权限行控制、会话归档，以及通过 MCP 工具服务器供外部助手接入。记录与密钥保存在本机 control 数据目录。需 macOS/Linux 与已有 harness 及其登录。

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

- 跨厂商 agent 互调：Claude 可向 Codex 或任意 OpenRouter 模型 agent 委派任务，结果回到同一会话
- 记录每次模型调用的完整请求/回复与成本
- 自动化步骤按计划、turn 结束或手动触发，可调用 agent、命令或 GitHub 服务
- 通过 MCP 工具服务器（/api/v0/mcp）与 REST/OpenAPI 供 agent 与脚本调用

## 适用场景

- 让不同厂商的编码 agent 协作并互相审查代码
- 集中审计团队所有 agent 的模型调用与开销
- 用自动化每天扫描仓库缺口、汇总 PR 与 issue

## 场景标签

`编码 Agent` `LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L26: - **You see every model call** and what it cost: exactly what each model was sent, piece by piece,

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 24 --> 877
    line [95, 96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794, 795, 803, 806]
```

2026-12-02 95 → 2026-12-31 806（+711）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e04c126715d6` · [字段定义](../../DATASET.md)*
