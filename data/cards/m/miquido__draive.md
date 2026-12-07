# miquido/draive

⭐ 111 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/miquido/draive) · [官网](https://www.miquido.com/) · 组织维护

**Python LLM agent 框架：构建生产级 agent 与工作流**

由 Miquido 开发的 Python 框架，用于构建生产级 LLM agent 与工作流：默认类型化输出（State 模型）、ctx.scope 显式状态与依赖生命周期管理、Python 函数注解即工具、多模态内容模型、内置检索（embeddings/VectorIndex）、guardrails（审核与运行时评估）、OpenTelemetry 遥测与 CI 评估器。模型可移植，通过 extras 接入 OpenAI/Anthropic/Gemini/Mistral/Cohere/Ollama/vLLM/Bedrock 等，另支持将 Claude Code、Codex 作为托管 agent 运行。要求 Python 3.15+。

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

## 能力要点

- Python 函数注解即可定义为 LLM 可调用工具
- 类型化结构化输出（schema-aware State 解码）
- 内置 embeddings 与 VectorIndex 支持检索工作流
- OpenTelemetry 遥测、评估器与 guardrails

## 适用场景

- 构建自主 agent 并将任意 Python 函数接入 LLM 调用
- 在 OpenAI/Claude/Gemini/Mistral 等提供方之间切换而不改业务代码
- 为 LLM 应用接入审核、运行时评估与可观测性
- 构建含 RAG 检索与结构化 Step 流水线的应用

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L9: 🏎️ Build production-ready GenAI systems with strict typing, clean architecture, and fast iteration.
> L11: Draive helps teams move from prompt experiments to dependable AI features: typed outputs, tool
> L74: - **Model-Agnostic by Design**: Built-in support for major hosted and self-hosted providers.

## 星数曲线

```mermaid
xychart-beta
    title "miquido/draive 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 110 --> 112
    line [111, 111]
```

2026-11-07 111 → 2026-12-07 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4a8a0c5a9331` · [字段定义](../../DATASET.md)*
