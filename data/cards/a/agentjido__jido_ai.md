# agentjido/jido_ai

⭐ 211 · Elixir · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agentjido/jido_ai) · [官网](https://jido.run/ecosystem/jido_ai) · 组织维护

**Elixir 开发者的 AI Agent 运行时层：工具调用与推理策略编排**

Jido 生态的核心包，以 Elixir 模块定义工具与 Agent，提供同步/异步请求执行，内置模型路由、重试与可观测性。支持 ReAct 工具调用循环及 CoT、ToT、GoT、TRM、Adaptive 等多种推理策略族；可通过 req_llm 抽象接入多个模型提供方。使用方式包括长期运行的 Agent 进程，或经 Jido.AI.ask/2 等门面函数直接调用模型而无需 Agent 进程。安装需配合 Jido 2.0，通过 Igniter 或 mix.exs 依赖添加。当前为 v2 RC 版本，Jido v3 起 AI 功能并入 jido 主包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 8 种内置推理策略族（ReAct、CoD、CoT、AoT、ToT、GoT、TRM、Adaptive）
- 请求级工具注册表过滤与替换（allowed_tools/tools/request_transformer）
- ReAct 运行时支持事件流、checkpoint/resume
- Jido.AI.Observe 提供稳定遥测事件名，策略/配额插件可确定性改写请求

## 适用场景

- 在 Elixir 应用中构建带工具调用循环的长期 Agent
- 为多步推理任务选用或切换固定推理策略
- 无需 Agent 进程时直接进行一次性文本生成与流式调用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L33: `jido_ai` is the AI runtime layer for Jido. You define tools and agents as Elixir modules, then run synchronous or 
> L50: Use `jido_ai` when you need long-lived agents, tool-calling loops, or explicit reasoning strategies. You can also u
> L148: |Tool-using agent loops|`Jido.AI.Agent`|ReAct strategy with request tracking and tool orchestration|

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/jido_ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 210 --> 212
    line [211, 211]
```

2026-12-03 211 → 2027-01-01 211（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `10582cb6fbde` · [字段定义](../../DATASET.md)*
