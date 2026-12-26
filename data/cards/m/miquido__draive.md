# miquido/draive

⭐ 111 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/miquido/draive) · [官网](https://www.miquido.com/) · 组织维护

**面向开发者的 Python LLM 框架：构建生产级 agent 与工作流**

Miquido 开发的 Python 框架，用于构建 LLM agent 与工作流，覆盖类型化结构化输出、Python 函数转工具、Step 流水线、guardrails、评估器与 OpenTelemetry 可观测性，并内置嵌入与 VectorIndex 检索工具。通过 optional extras 接入 OpenAI、Anthropic、Gemini、Mistral、Ollama、vLLM、Bedrock 等服务，还可托管 Claude Code 与 Codex CLI 为受管 agent，集成 MCP、Qdrant、SurrealDB、Postgres 等。要求 Python 3.15 以上。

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

- Python 函数加注解即定义为 LLM 可调用工具
- 类型化结构化输出与 Step/StepState 可组合工作流
- 内置评估器、guardrails 与 OpenTelemetry 遥测钩子
- 通过 optional extras 接入多家服务商并支持托管 Claude Code/Codex 为 agent

## 适用场景

- 构建自主 agent 与结构化 LLM 工作流
- 文档信息抽取与多模态（文本/图像/音频）处理
- 为 LLM 应用接入评估、guardrails 与可观测性
- 在多家模型服务商间切换而不改业务代码

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: 🏎️ Build production-ready GenAI systems with strict typing, clean architecture, and fast iteration.
> L54: - **🔄 Switch between providers** like OpenAI, Claude, Gemini, or Mistral in seconds
> L74: - **Model-Agnostic by Design**: Built-in support for major hosted and self-hosted providers.

## 星数曲线

```mermaid
xychart-beta
    title "miquido/draive 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 110 --> 112
    line [111, 111]
```

2026-11-27 111 → 2026-12-26 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `589e695e3a4b` · [字段定义](../../DATASET.md)*
