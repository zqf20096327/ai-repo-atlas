# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-09 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**面向系统程序员的 Ruby agent 运行时，管理工具循环**

以 Ruby gem 发布的 agentic runtime，核心是 LLM::Agent 高层接口：管理工具循环，支持重试预算与工具调用预算，异常以带内错误回传给模型，中断的工具调用会被自动关闭。并发由 Ractor/fork/Thread/Fiber（async gem 可选）实现，内置工具按需加载且 Ractor 安全，支持 MCP 与 A2A 工具、JSON Schema 结构化输出、上下文序列化落盘（含 ActiveRecord/Sequel 集成），并提供自带 eval 框架与 tracer（stderr 日志/OpenTelemetry/JSON）。仅依赖 Ruby 标准库，可选依赖按需引入。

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

- LLM::Agent 工具循环：重试/工具调用预算、异常带内回传、中断工具自动关闭
- Ractor/fork 并行与 Thread/Fiber 并发，内置工具与 MCP/A2A 工具默认 Ractor 安全
- Agent/Context 可序列化为 JSON 落盘或存入 ActiveRecord/Sequel 列，跨进程恢复
- 自带 eval 框架与 CLI runner，输出文本和 JSON 报告

## 适用场景

- 用 Ruby 构建可调用文件系统/git 等内置工具的 agent
- 为 agent 编写 eval 并用 CLI 批量跑分与生成报告
- 通过 tracer 将运行时事件导出到 OpenTelemetry 或自有数据库
- 需要将 agent 状态持久化并在其他进程/机器恢复的场景

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L13: > An agentic runtime for system programmers - in Ruby.
> L69: `LLM::Agent`
> L76: The runtime is designed to keep the tool loop alive and it will

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 141 --> 143
    line [142, 142]
```

2026-11-12 142 → 2026-12-11 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ddb0a6bbac20` · [字段定义](../../DATASET.md)*
