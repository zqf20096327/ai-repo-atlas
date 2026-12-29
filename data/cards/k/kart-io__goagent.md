# kart-io/goagent

⭐ 12 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kart-io/goagent) · [官网](https://pkg.go.dev/github.com/kart-io/goagent) · 组织维护 · 中文 README

**Go 服务用的可恢复、有预算、可观测的 AI Agent 执行内核**

为在生产环境运行 Agent 的 Go 服务提供执行内核：原生工具循环、带检查点与人工审批的持久化工作流图、请求预算控制、会话日志、OpenTelemetry 事件以及 MCP/A2A 协议接入。每次运行记录模型轮次与工具调用，进程重启后从检查点恢复继续执行；工具调用可暂停等待人工审批后在另一进程恢复。按 L1-L3 分层渐进采用，24 个执行路径包遵循 API 稳定性策略，正在向 v1.0.0 收敛，memory/management/harness/env 仍为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久化执行：记录每步模型轮次与工具调用，重启后从检查点恢复
- 人工审批作为一等暂停：节点、并行分支、工具可停等人工输入再恢复
- 根预算控制单次运行的模型请求数、token、工具调用与截止时间
- OpenTelemetry 追踪与只读执行事件（core/observe）

## 适用场景

- 生产 Go 服务中运行需跨重启存活的 Agent 任务
- 关键操作前需人工审批放行的自动化流程
- 需要限制模型调用成本与次数的 Agent 运行
- 通过 MCP/A2A 连接外部 Agent 与工具链

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: GoAgent is a recoverable, budgeted and observable agent execution kernel for Go services: a native tool loop, typed
> L72: - **Native tool loop** - the model picks tools or answers in a single streaming request (OpenAI, DeepSeek, Gemini a
> L79: - **A2A / MCP** - connect to external agents and MCP tools, and expose GoAgent through a shared task service with h

## 星数曲线

```mermaid
xychart-beta
    title "kart-io/goagent 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-20 10 → 2026-12-29 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f3d675d3a641` · [字段定义](../../DATASET.md)*
