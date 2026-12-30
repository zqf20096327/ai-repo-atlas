# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-29 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**Ruby 系统程序员的 agent 运行时：纯标准库可运行**

面向 Ruby 开发者的 LLM agent 运行时，默认仅依赖 Ruby 标准库，可选扩展 ActiveRecord/Sequel 持久化、curses 控制台界面与自定义 tracer/compactor。核心机制包括管理工具循环的 LLM::Agent（带重试与工具调用预算）、工具调用拦截（LLM::Intercept）、进程级中断（LLM.interrupt）、agent 崩溃恢复、Ractor/Thread/Fiber 等可一行切换的并发抽象，以及内置 eval 框架与 CLI。要求 Ruby4+ 与 JSON v3，通过 gem 安装。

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

- LLM::Agent 管理工具循环，含 retry 预算与工具调用预算
- 并发抽象一行切换：Ractor、Kernel.fork、Thread、Fiber、Async
- 内置 eval 框架与 CLI runner，输出 text/json 报告
- 工具调用可经 LLM::Intercept 重写或拒绝，覆盖 MCP/A2A 工具

## 适用场景

- 用 Ruby 构建 agent 应用并自定义工具
- 对 agent 编写 eval 评分测试
- 接入远程 MCP 服务器扩展 agent 能力
- 需要进程级中断与断电恢复的长时运行 agent

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L17: > An agentic runtime for system programmers - in Ruby.
> L47: 14+ providers.
> L74: The

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 141 --> 143
    line [142, 142]
```

2026-12-01 142 → 2026-12-30 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9d280371c0cb` · [字段定义](../../DATASET.md)*
