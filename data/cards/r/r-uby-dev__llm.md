# r-uby-dev/llm

⭐ 142 · Ruby · MIT · 推送 2026-12-16 · [GitHub](https://github.com/r-uby-dev/llm) · 个人维护

**给 Ruby 系统程序员的 LLM Agent 运行时**

以 Ruby gem 形式发布的 LLM agent 运行时，面向系统程序员。核心是 LLM::Agent 高层接口，管理 tool loop，提供重试预算、工具调用预算、异常回传模型等机制；并发由 Ractor/fork/Thread/Fiber 支持，可选 async gem。内置按需加载的工具集（如 git 工具），支持 MCP、A2A、provider 服务端工具，LLM::Intercept 可改写或拒绝工具调用，提供 eval 框架与 CLI runner，Agent/Context 可序列化到文件或 ActiveRecord/Sequel 数据库列。依赖仅 Ruby 标准库，可选依赖按需引入。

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

- tool loop 管理含重试预算、工具调用预算与中断机制
- Ractor/fork/Thread/Fiber 支持并发与并行工具执行
- 支持 MCP、A2A、server-side 工具及 LLM::Intercept 拦截层
- 内置 eval 框架与 CLI runner，Agent 可序列化恢复

## 适用场景

- 在 Ruby/Rails 项目中接入 LLM 并构建带工具的 agent
- 用 MCP/A2A 工具扩展 agent 能力并用 Intercept 做安全控制
- 为 agent 编写 eval 并通过 CLI 批量运行打分
- 把 agent 状态持久化到文件或数据库跨进程恢复

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: > An agentic runtime for system programmers - in Ruby.
> L73: `LLM::Agent`
> L15: The runtime supports concurrent and parallel tool execution.

## 星数曲线

```mermaid
xychart-beta
    title "r-uby-dev/llm 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 141 --> 143
    line [142, 142]
```

2026-11-18 142 → 2026-12-17 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cdf22876e710` · [字段定义](../../DATASET.md)*
