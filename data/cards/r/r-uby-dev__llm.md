# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-25 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**面向系统程序员的 Ruby LLM Agent 运行时**

用 Ruby 编写的 agentic 运行时，核心是 LLM::Agent 类管理工具循环，支持重试预算、工具调用预算、异常带内回传、中断注册表与拦截器。并发并行通过 Ractor、fork、Thread、Fiber 实现，内置按需加载的工具集（如 git），支持 MCP/A2A 工具接入、服务端工具、Files API、结构化输出（LLM::Schema）、流式回调，以及 Context/Agent 的 JSON 序列化和 ActiveRecord/Sequel 持久化。仅依赖 Ruby 标准库，可选用 opt-in 依赖扩展。安装用 gem install llm.rb，要求 Ruby4+。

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

- LLM::Agent 管理工具循环，支持重试与工具调用预算
- 通过 Ractor/fork/Thread/Fiber 实现并行与并发工具执行
- 内置 eval 框架对 agent 行为打分并输出文本/JSON 报告
- 支持 MCP/A2A 工具、Intercept 拦截、JSON 序列化与数据库持久化

## 适用场景

- 用 Ruby 构建 LLM agent 并行调用多种工具
- 为 agent 编写 eval 并生成行为分析报告
- 将 agent 状态序列化到文件或 ActiveRecord/Sequel 数据库
- 接入远程 MCP 服务器扩展 agent 工具能力

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > An agentic runtime for system programmers - in Ruby.
> L63: The
> L66: and it is recommended for most use-cases. It manages the tool loop

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 141 --> 143
    line [142, 142]
```

2026-11-27 142 → 2026-12-26 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4f5e621817e3` · [字段定义](../../DATASET.md)*
