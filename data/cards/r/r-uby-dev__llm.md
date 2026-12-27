# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-26 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**面向系统程序员的 Ruby agentic 运行时**

一个用 Ruby 编写的 agent 运行时，核心是 LLM::Agent 类管理工具循环（含重试预算与工具调用预算），异常以 in-band 错误回传模型，自动关闭中断的工具调用。并发/并行由 Ractor、fork、Thread、Fiber 及可选 async gem 提供，内置工具与 MCP/A2A 工具默认 Ractor-safe。自带小型 eval 框架与 CLI runner，支持 MCP 远程服务器接入与 provider 服务端工具。仅依赖 Ruby 标准库，可选依赖按需引入；要求 Ruby4+ 与 JSON v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM::Agent 管理工具循环，支持重试预算与工具调用预算
- Ractor/fork 并行与 Thread/Fiber/async 并发执行
- 内置 eval 框架与 llm.rb eval CLI，输出文本与 JSON 报告
- 支持 MCP、A2A 工具接入与 LLM::Intercept 拦截改写工具调用

## 适用场景

- 用 Ruby 构建带工具循环的 agent 应用
- 为 agent 编写 eval 并用 CLI 批量运行评分
- 通过 MCP 把远程服务器工具接入 agent
- 在 Rails/ActiveRecord 或 Sequel 项目中集成 agent 能力

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L13: > An agentic runtime for system programmers - in Ruby.
> L15: The runtime supports concurrent and parallel tool execution.
> L66: and it is recommended for most use-cases. It manages the tool loop

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 141 --> 143
    line [142, 142]
```

2026-11-28 142 → 2026-12-27 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `513a6c10c9ca` · [字段定义](../../DATASET.md)*
