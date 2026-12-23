# crmne/ruby_llm

⭐ 4,549 · Ruby · MIT · 推送 2026-12-22 · [GitHub](https://github.com/crmne/ruby_llm) · [官网](https://rubyllm.com/) · 个人维护

**面向 Ruby 开发者的统一 AI 框架：一套 API 接入多模型**

为 Ruby/Rails 应用提供统一的模型接入框架，覆盖对话、流式输出、附件理解、结构化输出、工具调用、Agent 定义、评估（Evaluation）、图像/视频/语音/OCR/嵌入/重排/内容审核等操作。通过同一 API 接入 28 个 provider，含本地 Ollama 与任意 OpenAI 兼容端点；提供 Active Record 持久化、Hotwire 流式、成本追踪、OpenTelemetry 观测。安装用 bundle add，示例需自行配置各 provider 的 API key。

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

- 同一 chat.ask API 覆盖托管与本地 provider，支持 OpenAI 兼容端点
- 工具调用、MCP 服务器类、Agent 与 agentic loop、评估与 Judge
- Rails 集成：Active Record 持久化、Hotwire 流式、生成器搭建聊天界面
- 成本追踪、token 计数、fallback 重试与 OpenTelemetry 追踪

## 适用场景

- 在 Rails 应用中为用户搭建聊天与文件问答功能
- 用 Ruby 定义带工具的 Agent 并用数据集做评估
- 统一接入多家模型 provider，避免为每家写适配代码
- 在应用内调用图像生成、语音转录、OCR 等能力

## 场景标签

`Agent 框架` `模型评测` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Build AI features the Ruby way: models, tools, agents, evaluations, and Rails conventions, designed together, with 
> L36: RubyLLM gives you one framework for all of them. The same `chat.ask` works with GPT, Claude, Gemini, or a model on 

## 星数曲线

```mermaid
xychart-beta
    title "crmne/ruby_llm 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4522 --> 4551
    line [4524, 4525, 4526, 4527, 4532, 4533, 4534, 4538, 4539, 4540, 4542, 4545, 4546, 4547, 4549]
```

2026-11-24 4,524 → 2026-12-23 4,549（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ac99b682eec2` · [字段定义](../../DATASET.md)*
