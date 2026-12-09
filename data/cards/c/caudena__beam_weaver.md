# caudena/beam_weaver

⭐ 65 · Elixir · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/caudena/beam_weaver) · [官网](https://docs.weavescope.com/beamweaver) · 组织维护

**Elixir 原生 LLM Agent 与工作流框架**

面向 Elixir/OTP 开发者的库，提供声明式 Agent、类型化工具、结构化输出、有向图状态工作流、Ecto 持久化检查点、人机协同审批、中间件、deep-agent 工作区、确定性测试与 WeaveScope 追踪。运行于 OTP 监督树，无需 Python sidecar 与托管控制面；需 Elixir 1.19+，通过 mix.exs 引入。检查点支持 PostgreSQL 与 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Graph DSL 支持并行分支、join、map-reduce、有界循环与静态校验
- Checkpoint.Ecto（PostgreSQL/SQLite）与 ETS 检查点，支持故障恢复与重放
- 人机协同 interrupt_on 暂停与 :approve/:edit/:reject/:respond 恢复
- 内置 OpenAI、Anthropic、Google Gemini、xAI、DeepSeek、Moonshot 等 adapter

## 适用场景

- 在 Phoenix/OTP 应用中构建多步 LLM Agent 工作流
- 高风险工具调用前插入人工审批环节
- 需要跨进程重启恢复的长时工作流编排
- 用 fake:chat 与 YAML cassettes 做确定性测试

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: BeamWeaver goes beyond basic chat wrappers and linear tool loops. In one
> L28: BeamWeaver ships the full agent and workflow runtime on one execution engine,
> L149: Built-in adapters cover **OpenAI** (Responses, Chat Completions, Embeddings,

## 星数曲线

```mermaid
xychart-beta
    title "caudena/beam_weaver 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-15", "2026-12-09"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-10 64 → 2026-12-09 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `02e9a41fed4c` · [字段定义](../../DATASET.md)*
