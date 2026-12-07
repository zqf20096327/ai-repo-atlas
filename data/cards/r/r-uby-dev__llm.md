# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-06 · [GitHub](https://github.com/r-uby-dev/llm) · 组织维护

**面向系统程序员的 Ruby Agent 运行时与 LLM 框架**

一个用 Ruby 编写的 agentic 运行时：提供 LLM::Agent 高层接口管理工具循环（含重试与工具调用预算）、LLM::Tool 工具定义、LLM::Schema 结构化输出、LLM::Stream 流式回调、LLM::Intercept 工具调用拦截、进程级中断注册表、Agent/Context 的 JSON 序列化与文件恢复，以及三种内置 Tracer（stderr 日志、OTLP 导出、JSON 日志）。并发/并行基于 Ractor、fork、Thread、Fiber，内置工具按需加载，支持 MCP 与 A2A 工具调用，支持 ActiveRecord/Sequel 持久化，可配合 Rails 使用，仅依赖 Ruby 标准库。面向使用 Ruby 的系统程序员。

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

- 管理工具循环的 LLM::Agent 接口，含重试预算与工具调用预算
- Ractor/fork/Thread/Fiber 实现并发与并行工具执行，工具默认 Ractor-safe
- 内置 eval 框架与 CLI runner，输出文本和 JSON 报告
- MCP/A2A 工具接入与 Agent/Context 序列化到文件或数据库

## 适用场景

- 用 Ruby 构建带工具循环的 LLM agent
- 为 agent 编写 eval 并用 CLI 批量运行评分
- 将 agent 状态序列化到文件或数据库以跨进程恢复

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > An agentic runtime for system programmers - in Ruby.
> L75: and it is recommended for most use-cases. It manages the tool loop
> L16: 15+ providers.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f3139e2bcb7e` · [字段定义](../../DATASET.md)*
