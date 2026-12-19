# crmne/ruby_llm

⭐ 4,546 · Ruby · MIT · 推送 2026-12-19 · [GitHub](https://github.com/crmne/ruby_llm) · [官网](https://rubyllm.com/) · 个人维护

**Ruby 开发者的统一 AI 框架：一套 API 接入多家模型**

面向 Ruby/Rails 开发者的 AI 框架，将多家模型供应商收敛到同一套 API 与约定之下。功能覆盖对话、流式输出、多模态附件、结构化输出、工具调用、Agent 定义、评测（Evaluation/Judge）、图像/视频/语音生成、转录、OCR、嵌入、重排序与内容审核。Rails 侧提供 Active Record 持久化、Hotwire 流式与生成器；生产侧提供成本追踪、OpenTelemetry 追踪与 Fiber 并发。通过 bundle 安装 gem，需配置各供应商 API key。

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

- 28 家供应商统一 API，含本地 Ollama 与任意 OpenAI 兼容端点
- 工具调用、Agent、agentic loop 与 MCP 服务器类集成
- 评测体系：数据集 + 模型判定 + Ruby 断言
- Rails 集成：Active Record 持久化、Hotwire 流式、生成器

## 适用场景

- 在 Rails 应用中接入多家大模型并做对话持久化
- 用 Ruby 定义带工具调用的 Agent 与工作流
- 对 Agent 输出做数据集化评测与成本追踪
- 统一调用图像生成、转录、OCR、嵌入等模型能力

## 场景标签

`Agent 框架` `模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The Ruby AI framework
> L36: RubyLLM gives you one framework for all of them. The same `chat.ask` works with GPT, Claude, Gemini, or a model on 
> L264: * **Providers:** OpenAI, Azure, xAI, Anthropic, Gemini, VertexAI, Bedrock, Cohere, DeepSeek, Hetzner, Meta, MiniMa

## 星数曲线

```mermaid
xychart-beta
    title "crmne/ruby_llm 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4518 --> 4547
    line [4520, 4521, 4522, 4524, 4525, 4526, 4527, 4532, 4533, 4534, 4538, 4539, 4540, 4542, 4545]
```

2026-11-20 4,520 → 2026-12-19 4,545（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7b31badcf827` · [字段定义](../../DATASET.md)*
