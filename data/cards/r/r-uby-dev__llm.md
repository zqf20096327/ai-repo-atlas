# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-06 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**Ruby 下的 agentic 运行时：为系统程序员构建 LLM agent**

以 Ruby gem 发布的 agentic 运行时，核心是 LLM::Agent 类管理工具循环，支持重试预算、工具调用预算、异常回收与中断注册表。并发/并行通过 Ractor、fork、Thread、Fiber 及可选 async gem 实现；内置按需加载的工具集（如 git 工具集），支持 MCP 与 A2A 工具调用并默认 Ractor-safe。附带微型 eval 框架、工具调用拦截器、结构化输出（Schema）、序列化持久化（含 ActiveRecord/Sequel 集成）与 Tracer（stderr 日志/OpenTelemetry/JSON）。仅依赖 Ruby 标准库，可选依赖按需启用；v22 需 Ruby4+，v17 需 Ruby 3.4+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM::Agent 管理工具循环，支持重试预算与工具调用预算
- Ractor/fork 并行、Thread/Fiber 并发，内置工具与 MCP/A2A 工具默认 Ractor-safe
- 内置 eval 框架，输出 text/json 报告分析 agent 行为
- Context/Agent 可序列化为 JSON 持久化，支持 ActiveRecord/Sequel 集成

## 适用场景

- 用 Ruby 构建带工具调用的 LLM agent 应用
- 为 agent 编写评测（eval）并生成行为分析报告
- 在 Rails 项目中持久化与恢复 agent 会话
- 通过 OpenTelemetry 导出 agent 运行时遥测数据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: > An agentic runtime for system programmers - in Ruby.
> L13: The runtime supports concurrent and parallel tool execution.
> L67: `LLM::Agent`

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 141 --> 146
    line [145, 142, 142]
```

2026-11-07 145 → 2026-12-07 142（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9416e8dab1f8` · [字段定义](../../DATASET.md)*
