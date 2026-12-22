# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-21 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**面向系统程序员的 Ruby agent 运行时，管理 LLM 工具循环**

以 Ruby gem 发布的 LLM agent 运行时，核心是 LLM::Agent 类管理工具循环，含重试预算、工具调用预算、异常回收与工具调用自动关闭机制。支持 Ractor/fork 并行与 Thread/Fiber/async 并发执行，内置按需加载的工具集（如 git 工具集），支持 MCP 与 A2A 工具接入、服务端工具、LLM::Intercept 参数改写与拒绝、JSON Schema 结构化输出、上下文/agent JSON 序列化持久化，可配合 ActiveRecord 与 Sequel 存储。仅需 Ruby 标准库即可运行，可选依赖按需引入。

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
- Ractor/fork 并行与 Thread/Fiber/async 并发，内置工具默认 Ractor-safe
- 内置按需加载工具集，支持 MCP/A2A 工具与服务端工具
- 自带 eval 框架与 CLI runner，输出文本与 JSON 报告

## 适用场景

- 用 Ruby 为应用构建带工具调用能力的 LLM agent
- 为 agent 编写 eval 用例并批量运行打分
- 通过 MCP/A2A 接入外部工具服务器扩展 agent 能力
- 将 agent 状态序列化到文件或数据库实现跨进程恢复

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > An agentic runtime for system programmers - in Ruby.
> L74: class is the default high-level interface,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `11333b6d0d86` · [字段定义](../../DATASET.md)*
