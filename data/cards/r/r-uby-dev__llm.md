# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-21 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**面向 Ruby 系统程序员的 LLM agent 运行时**

以 Ruby gem 分发的 agentic 运行时，提供 LLM::Agent 高层接口管理工具循环（含重试与工具调用预算）、内置工具按需加载、MCP/A2A 工具接入、拦截器、进程级中断注册表与 eval 评测框架。并发与并行执行由 Thread/Fiber/async gem 与 Ractor/fork 提供，工具默认 Ractor-safe。仅依赖 Ruby 标准库，可选集成 ActiveRecord/Sequel 持久化，Agent 与 Context 可序列化到文件或数据库。面向 Ruby 开发者构建 agent 应用。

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

- LLM::Agent 管理 tool loop，含重试预算与工具调用预算
- 13+ provider 接入，支持并发/并行工具执行（Ractor、fork、Thread、Fiber）
- 内置按需加载工具集（如 git），支持 MCP/A2A 远程工具与拦截器
- 自带 eval 框架与 CLI runner，输出文本与 JSON 报告

## 适用场景

- 在 Ruby/Rails 项目中构建带工具调用的 agent
- 为 agent 编写 eval 并用 CLI 批量运行生成报告
- 接入 MCP 服务器扩展 agent 的外部工具
- 将 agent 状态序列化到文件或数据库以恢复会话

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > An agentic runtime for system programmers - in Ruby.
> L15: The runtime supports concurrent and parallel tool execution.
> L26: It requires nothing but Ruby's standard library.

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 141 --> 143
    line [142, 142]
```

2026-11-23 142 → 2026-12-22 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5092aea89689` · [字段定义](../../DATASET.md)*
