# agentjido/jido_ai

⭐ 211 · Elixir · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/agentjido/jido_ai) · [官网](https://jido.run/ecosystem/jido_ai) · 组织维护

**Elixir agent 的 AI 运行时层：LLM 编排与推理策略**

Jido 生态的核心包，为 Elixir agent 提供 AI 运行时层：以 Elixir 模块定义工具与 agent，通过内置模型路由、重试与可观测性运行同步或异步请求。内置八种推理策略族（ReAct、CoD、CoT、AoT、ToT、GoT、TRM、Adaptive），支持请求级工具过滤与替换、流式输出与 checkpoint/resume，也提供无需 agent 进程的一次性文本生成 API。通过 Hex.pm 分发，提供 Igniter 安装器与手动依赖配置两种安装方式。README 注明 v2 在 v3 稳定版发布后维护一年。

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

- 八种内置推理策略族（ReAct/CoD/CoT/AoT/ToT/GoT/TRM/Adaptive）
- 内置模型路由、重试与可观测性（telemetry 事件名稳定）
- 请求级工具注册表过滤/替换与 request_transformer
- 独立 ReAct 运行时支持事件流与 checkpoint/resume

## 适用场景

- 在 Elixir 中构建带工具调用循环的长生命周期 agent
- 为固定任务选择并控制特定推理策略
- 在现有 workflow/job 中直接调用 LLM 而不定义 agent 模块

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L33: `jido_ai` is the AI runtime layer for Jido. You define tools and agents as Elixir modules, then run synchronous or 
> L29: Build tool-using Elixir agents with explicit reasoning strategies and production-ready request orchestration.

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/jido_ai 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 210 --> 212
    line [211, 211]
```

2026-12-01 211 → 2026-12-30 211（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `afd2ca73418c` · [字段定义](../../DATASET.md)*
