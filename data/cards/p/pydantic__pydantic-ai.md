# pydantic/pydantic-ai

⭐ 21,623 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/pydantic/pydantic-ai) · [官网](https://pydantic.dev/pydantic-ai) · 组织维护

**Python 类型安全的 AI Agent SDK：构建、运行与评测 AI 应用**

Pydantic AI 是一个 Python AI SDK，提供带类型约束的 agent 循环，模型可通过字符串切换并支持失败回退。同一 agent 可部署于 Web 前端、终端、语音通话、后台队列等场景，覆盖结构化数据抽取、实时语音、图像生成与嵌入。配套 Pydantic AI Harness 提供记忆、guardrails、子 agent、持久化等能力，另有 Evals 评测、Graph 控制流、Logfire 可观测性与 Gateway 统一接入等独立包。安装基于 uv/pip，无需 API key 即可用内置 test 模型起步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,475 位贡献者
- 涨星:近 1 天 **+25**(自 20261016 起算)
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 类型端到端：结构化输出、类型化依赖注入与工具签名校验
- 模型以字符串切换，支持多 provider 与失败回退
- 十种持久化引擎（Temporal/DBOS/Prefect 等）支持 durable execution
- OpenTelemetry 原生埋点，配合 Logfire/Evals 做追踪与评测

## 适用场景

- 构建带类型校验的结构化数据抽取 agent
- 在终端或 Web 前端部署编码 agent
- 将 agent 运行于持久化工作流以处理长任务
- 对 agent 输出与工具调用轨迹做数据集/线上评测

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Pydantic AI** is the Python AI SDK: a typed, extensible agent loop with every model a string swap away, and anoth
> L20: **Pydantic AI Harness** has everything an agent needs for complex, long-running work, snapped on as capabilities, f
> L164: - **Any model, one Python API.** Virtually every model and provider (OpenAI, Anthropic, Google, Bedrock, Azure AI 

## 星数曲线

```mermaid
xychart-beta
    title "pydantic/pydantic-ai 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 21128 --> 21668
    line [21173, 21194, 21209, 21224, 21247, 21261, 21278, 21295, 21316, 21328, 21337, 21357, 21388, 21415, 21431, 21436, 21452, 21476, 21503, 21521, 21545, 21548, 21556, 21591, 21623, 21623]
```

2026-11-12 21,173 → 2026-12-11 21,623（+450）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `92461d57f938` · [字段定义](../../DATASET.md)*
