# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-11-29 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**给系统程序员的 Ruby agentic 运行时：构建与运行 LLM agent**

以 Ruby gem 形式提供的 agent 运行时，核心是 LLM::Agent 的工具循环管理，附带重试预算、工具调用预算、进程级注册表中断、参数改写/拦截、Agent 与上下文的 JSON 序列化与文件持久化、结构化输出 Schema、流式回调与三种内置 tracer（含 OpenTelemetry 导出）。并发与并行执行基于 Ractor、fork、Thread、Fiber；MCP 与 A2A 工具默认 Ractor 安全。仅依赖 Ruby 标准库，ActiveRecord/Sequel、async gem 等为可选扩展，内置工具按需加载。含面向 agent 的 eval 框架与 CLI 运行器。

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

- LLM::Agent 工具循环管理：重试预算、工具调用预算、异常带内上报
- MCP 与 A2A 工具接入，内置工具按需加载且默认 Ractor 安全
- Agent/Context 可 JSON 序列化到文件或 ActiveRecord/Sequel 数据库列
- 内置 agent eval 框架与 CLI（llm.rb eval），支持多采样运行

## 适用场景

- 在 Ruby/Rails 项目中构建带工具调用的 agent
- 通过 ActiveRecord/Sequel 持久化并跨进程恢复 agent 会话
- 为 agent 编写 eval 并用 CLI 批量采样运行

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L11: > An agentic runtime for system programmers - in Ruby.
> L74: class is the default high-level interface,

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 141 --> 146
    line [144, 145, 142, 142]
```

2026-10-29 144 → 2026-12-01 142（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `00819d8f88cb` · [字段定义](../../DATASET.md)*
