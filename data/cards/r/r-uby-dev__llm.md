# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-24 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**面向系统程序员的 Ruby Agent 运行时**

以 Ruby gem 形式提供的 agentic 运行时：LLM::Agent 类管理工具循环，支持工具调用的重试预算与工具调用预算，异常以带内错误回传给模型以调整行为。并发工具执行由 Ractor、fork、Thread、Fiber 提供，async gem 为可选依赖。仅依赖 Ruby 标准库，可按需加载内置工具集（如 git 子命令工具），并支持 MCP/A2A 工具、服务器端工具、结构化输出与 eval 评测框架。可与 ActiveRecord/Sequel 集成，也可脱离 Rails 使用。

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

- 并发与并行工具执行（Ractor/fork/Thread/Fiber/async）
- 内置 eval 框架：以评分方式评测 agent 行为并输出文本/JSON 报告
- 支持 MCP 与 A2A 工具调用及 Intercept 拦截改写
- 仅依赖 Ruby 标准库，13+ provider 可选

## 适用场景

- 在 Ruby/Rails 项目中构建带工具调用的 agent
- 为 agent 编写可评分的 eval 测试并生成报告
- 通过 MCP 或 A2A 协议接入远程工具服务

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > An agentic runtime for system programmers - in Ruby.
> L15: The runtime supports concurrent and parallel tool execution.
> L75: and it is recommended for most use-cases. It manages the tool loop

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 141 --> 143
    line [142, 142]
```

2026-11-25 142 → 2026-12-24 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e843b47aad8d` · [字段定义](../../DATASET.md)*
