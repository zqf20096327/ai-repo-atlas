# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-04 · [GitHub](https://github.com/r-uby-dev/llm) · 组织维护

**面向系统程序员的 Ruby Agent 运行时**

以 Ruby gem 形式提供的 Agent 运行时，提供 LLM::Agent 工具循环管理、重试与工具调用预算、异常回传模型重试、MCP/A2A 工具接入、内置工具集（git、exec、文件读写等）按需加载，并通过 Ractor/Thread/Fiber/fork 支持并发与并行工具执行。含 eval 评测框架、Intercept 工具调用改写/拦截、全局 Agent 中断注册表、Agent 序列化到文件或 ActiveRecord/Sequel 数据库列、以及多种内置 tracer（stderr 日志、OpenTelemetry OTLP、JSON 日志）。仅依赖 Ruby 标准库，可选依赖按需启用；v17 需 Ruby 3.4+，v22 需 Ruby4+。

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

- 工具循环运行时：重试/工具调用预算、异常带内回传、自动关闭未完成 tool call
- Ractor 与 fork 并行、Thread/Fiber 并发执行工具，内置工具与 MCP/A2A 工具默认 Ractor 安全
- 支持 MCP 与 A2A 协议接入外部工具，Intercept 可改写或拒绝工具调用
- Agent/Context 可序列化到文件或数据库，内置 OpenTelemetry 等 tracer

## 适用场景

- 在 Ruby/Rails 项目中构建带工具循环的 LLM Agent
- 通过 MCP 或 A2A 服务器接入外部工具供模型调用
- 为 Agent 编写 eval 评测并生成文本/JSON 报告
- 生产环境通过 tracer 导出 OpenTelemetry 遥测

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: > An agentic runtime for system programmers - in Ruby.
> L13: The runtime supports concurrent and parallel tool execution.
> L14: 15+ providers.
> L64: ### Agents
> L200: The MCP example uses the HTTP transport to connect to

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 141 --> 146
    line [144, 145, 142, 142]
```

2026-11-02 144 → 2026-12-05 142（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `37b11cfb8f08` · [字段定义](../../DATASET.md)*
