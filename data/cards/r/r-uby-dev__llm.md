# r-uby-dev/llm

⭐ 138 · Ruby · MIT · 推送 2026-12-31 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**面向系统程序员的 Ruby agentic 运行时**

以 Ruby 标准库为默认依赖的 agent 运行时，提供 LLM::Agent 工具循环管理（重试与工具调用预算）、异常就地回报、中断恢复（LLM.interrupt）、文件系统记忆持久化、上下文压缩器与追踪器扩展点，以及流式输出接口。并发/并行工具执行可在 Ractor、Kernel.fork、Thread、Fiber、Async 间一行切换。内置 eval 评测框架与 CLI runner，按需加载内置工具（如 git 工具集），支持 MCP 与 A2A 工具接入，声明支持 14+ 提供商。需 Ruby4+ 与 JSON v3。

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

- 工具循环内建重试预算、工具调用预算与异常就地回报机制
- 并发/并行工具执行可在 Ractor/Kernel.fork/Thread/Fiber/Async 间一行切换
- 内建 eval 框架与 runner，输出文本与 JSON 报告
- 支持 MCP、A2A 及提供商 server-side 工具，默认仅依赖 Ruby 标准库

## 适用场景

- 用 Ruby 编写带工具循环与预算控制的 agent
- 为 agent 编写 eval 评分并生成分析报告
- 通过 MCP/A2A 接入远程工具服务
- 在 Rack/Rails 应用中嵌入 agent 能力

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: > An agentic runtime for system programmers - in Ruby.
> L74: The
> L125: An eval is like a unit test but for your agent. The runtime

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 137 --> 143
    line [142, 138, 138]
```

2026-12-03 142 → 2027-01-01 138（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `efaf1e87fb1d` · [字段定义](../../DATASET.md)*
