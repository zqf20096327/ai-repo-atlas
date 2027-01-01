# StaysUp/agentbus

⭐ 806 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**编码 agent 的跨厂商网关：统一记录每次模型调用、成本与完整会话**

AgentBus 是运行在现有编码 agent（Claude Code、Codex、Antigravity、OpenCode 等）与模型厂商之间的网关，记录每次模型调用的完整内容与成本，并支持 agent 之间互相提问、委派任务与审查工作，结果回到同一会话；消息可在 agent 运行中途送达。提供定时自动化、可视化 cockpit、REST API 与 MCP 工具服务器；会话与密钥记录保存在本地。安装需 macOS/Linux 及一个已装好的 harness，支持安装脚本、Homebrew 与 go install 源码构建（源码构建无 cockpit）。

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

- 跨厂商 agent 互调：一个 agent 可请另一厂商 agent 回答、接任务或做审查
- 每次模型调用的请求、回复与成本均有记录
- 自动化按计划、turn 结束或手动触发，可调用 agent、命令或 GitHub 等服务
- 对外提供 API 与 MCP 工具服务器，外部助手可接入

## 适用场景

- 统一查看并管理多个编码 agent 的会话与模型开销
- 让不同厂商的 agent 互相审查彼此的代码改动
- 用定时自动化每日扫描仓库缺口、处理 PR 与 issue

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: AgentBus runs the coding agents you already have: Claude Code, Codex, Antigravity, OpenCode or any
> L18: OpenRouter model. It sits between them and the model vendors, and it records every step.
> L30:  service such as GitHub.

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 877
    line [96, 238, 257, 267, 268, 271, 278, 279, 280, 281, 769, 776, 777, 781, 787, 789, 794, 795, 803, 806, 806]
```

2026-12-03 96 → 2027-01-01 806（+710）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `407dacf42b8d` · [字段定义](../../DATASET.md)*
