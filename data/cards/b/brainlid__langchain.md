# brainlid/langchain

⭐ 1,221 · Elixir · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/brainlid/langchain) · [官网](https://hexdocs.pm/langchain/) · 个人维护

**Elixir 版 LangChain 风格框架：让 Elixir 项目接入 LLM**

面向 Elixir 开发者的 LangChain 风格框架库，通过 LangChain.Chains.LLMChain 将语言模型接入应用：支持多聊天模型通道（Anthropic、OpenAI、xAI、Gemini、DeepSeek、Ollama、Bumblebee 自托管等）、OpenAI 兼容服务适配模块、自定义 Elixir 函数暴露给 LLM（LangChain.Function）、流式与工具调用、前缀 prompt 缓存配置。不追求与 JS/Python 版对等，采用函数式设计。安装要求 Elixir 1.17+，通过 mix.exs 添加依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型通道：Claude/GPT/Grok/Gemini/DeepSeek/Ollama/Bumblebee 等
- ChatOpenAICompatible 模块适配 vLLM、Groq、OpenRouter 等 OpenAI 兼容服务
- LangChain.Function 将应用函数暴露给 LLM 并可限定权限上下文
- AWS Bedrock Mantle 通道支持推理内容提取与 SigV4 认证

## 适用场景

- 在 Elixir/Phoenix 应用中集成聊天模型与自托管模型
- 将应用的数据和功能通过工具调用暴露给 LLM
- 通过 OpenAI 兼容端点接入本地推理服务器

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Elixir LangChain enables Elixir applications to integrate AI services and self-hosted models into an application.
> L29: **LangChain** is a framework for developing applications powered by language models. It enables applications that a
> L36: 1. **Components:** abstractions for working with language models, along with a collection of implementations for ea

## 星数曲线

```mermaid
xychart-beta
    title "brainlid/langchain 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1215 --> 1222
    line [1216, 1217, 1219, 1218, 1219, 1220, 1221, 1221]
```

2026-11-27 1,216 → 2026-12-26 1,221（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ffb80003cbff` · [字段定义](../../DATASET.md)*
