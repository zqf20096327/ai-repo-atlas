# crmne/ruby_llm

⭐ 4,542 · Ruby · MIT · 推送 2026-12-17 · [GitHub](https://github.com/crmne/ruby_llm) · [官网](https://rubyllm.com/) · 个人维护

**Ruby 开发者的统一 AI 框架：一套 API 接入多家模型**

面向 Ruby/Rails 开发者的 AI 框架，将 chat、图像/视频/语音生成、转录、OCR、embeddings、rerank、moderation、工具调用与 Agent 等能力收拢在统一 API 下。同一套 chat.ask 可在 GPT、Claude、Gemini 及本地模型间切换，提供 23 个 provider 接入与 OpenAI 兼容端点连接。Rails 集成提供 Active Record 持久化、Hotwire 流式输出与生成器；另含评估（Evaluation）、Judge 判分、成本追踪与 OpenTelemetry 可观测性。通过 RubyGems 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 覆盖对话、多模态附件、结构化输出与流式响应
- 23 个 provider 与任意 OpenAI 兼容端点接入
- Tool/Agent/MCP/工作流与评估数据集支持
- Rails 集成：Active Record 持久化、Hotwire 流式、生成器

## 适用场景

- 在 Rails 应用中为现有业务接入对话与文档理解能力
- 用统一代码在多家模型供应商之间切换
- 构建带工具调用与人工审批的 Agent
- 用数据集对 Agent 回答做回归评估

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L36: RubyLLM gives you one framework for all of them. The same `chat.ask` works with GPT, Claude, Gemini, or a model on 
> L217: More than a client for model APIs. RubyLLM gives your application the conventions, the runtime, and every piece in
> L264: * **Providers:** OpenAI, Azure, xAI, Anthropic, Gemini, VertexAI, Bedrock, Cohere, DeepSeek, Hetzner, Meta, MiniMa

## 星数曲线

```mermaid
xychart-beta
    title "crmne/ruby_llm 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 4515 --> 4544
    line [4517, 4520, 4521, 4522, 4524, 4525, 4526, 4527, 4532, 4533, 4534, 4538, 4539, 4540, 4542]
```

2026-11-19 4,517 → 2026-12-18 4,542（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `72ce0d675ea2` · [字段定义](../../DATASET.md)*
