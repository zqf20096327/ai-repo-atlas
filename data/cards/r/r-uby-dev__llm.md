# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-26 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**面向系统程序员的 Ruby LLM agent 运行时**

Ruby 编写的 agentic 运行时：提供 LLM::Agent 高层接口管理工具循环，含重试与工具调用预算、异常回传模型、中断注册表、工具调用拦截器与 eval 评测框架。并行执行基于 Ractor 与 fork，并发基于 Thread/Fiber 与可选 async gem。仅依赖 Ruby 标准库，可选 ActiveRecord/Sequel 集成，内置工具按需加载，支持 MCP 与 A2A 工具接入。安装为 gem install llm.rb，需 Ruby4+ 与 JSON v3。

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

- 支持 14+ provider，示例覆盖 DeepSeek、OpenAI 等
- 并行/并发执行：Ractor、fork、Thread、Fiber、可选 async
- 内置 eval 评测框架，输出文本与 JSON 报告
- MCP 与 A2A 工具接入，全部 Ractor-safe

## 适用场景

- 用 Ruby 构建带工具循环的 LLM agent 应用
- 在 Rails/Sequel/ActiveRecord 项目中接入 agent
- 为 agent 行为编写可评分的 eval 测试
- 通过 MCP 连接远程工具服务器

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5cbe1956728a` · [字段定义](../../DATASET.md)*
