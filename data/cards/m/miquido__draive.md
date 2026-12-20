# miquido/draive

⭐ 111 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/miquido/draive) · [官网](https://www.miquido.com/) · 组织维护

**面向开发者的 Python LLM Agent 与工作流框架**

由 Miquido 开发的 Python 框架，用于构建 LLM agent 与工作流：提供类型化结构化输出、Python 函数即工具、多模态内容处理、Step 流水线、guardrails（含内容审核与运行时评估）、内置 embeddings 与 VectorIndex 的检索支持，以及日志/指标/追踪的可观测性钩子（兼容 OpenTelemetry）。通过 extras 提供多家模型服务商与服务的集成，含托管 agent 集成与 agent skill 文件。要求 Python 3.15+，MIT 许可，文档与示例仓库另附。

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
- 多服务商集成：OpenAI、Anthropic、Gemini、Mistral、Cohere、Ollama、vLLM、Bedrock 等 extras
- 内置评估器、guardrails 与 OpenTelemetry 兼容的可观测性
- 内置 embeddings 与 VectorIndex 支持 RAG 工作流

## 适用场景

- 构建自主 agent 与结构化工作流
- 文档信息抽取与多模态（文本/图像/音频）处理
- 在 CI 中对 LLM 应用做质量评估与回归监测
- 在多个模型服务商之间切换而不改业务代码

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: Draive helps teams move from prompt experiments to dependable AI features: typed outputs, tool
> L45: Draive is built for developers who want clarity, flexibility, and control when working with LLMs.
> L74: - **Model-Agnostic by Design**: Built-in support for major hosted and self-hosted providers.

## 星数曲线

```mermaid
xychart-beta
    title "miquido/draive 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 110 --> 112
    line [111, 111]
```

2026-11-21 111 → 2026-12-20 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4ae2a65b7d93` · [字段定义](../../DATASET.md)*
