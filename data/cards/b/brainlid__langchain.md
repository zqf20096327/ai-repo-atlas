# brainlid/langchain

⭐ 1,220 · Elixir · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/brainlid/langchain) · [官网](https://hexdocs.pm/langchain/) · 个人维护

**Elixir 开发者用 LLM 接入框架，链接多模型与应用数据**

面向 Elixir 应用的大语言模型集成框架：以 LangChain.Chains.LLMChain 为核心模块，支持将 LLM 与应用的数据、函数连接起来。内置多种聊天模型适配（Anthropic、OpenAI、xAI Grok、AWS Bedrock Mantle、DeepSeek 等），并通过 ChatOpenAICompatible 模块统一接入 OpenAI 兼容服务；支持将自定义 Elixir 函数暴露给 LLM 调用（tool calling）、流式输出、prompt caching 配置。要求 Elixir 1.17+，通过 mix.exs 依赖方式安装，API key 经环境变量或函数解析配置。不追求与 JS/Python 版 LangChain 的功能对等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Anthropic、OpenAI、xAI、DeepSeek、Gemini 等多个聊天模型适配模块
- ChatOpenAICompatible 模块接入 Cloudflare Workers AI、Groq、OpenRouter、vLLM、Ollama 等 OpenAI 兼容服务
- LangChain.Function 将应用侧自定义 Elixir 函数暴露给 LLM（tool calling）
- AWS Bedrock Mantle 支持 Bearer token 与 AWS SigV4 两种认证及 reasoning 提取

## 适用场景

- 在 Elixir/Phoenix 应用中接入 LLM 服务或本地模型
- 让 LLM 调用应用内的自定义函数与数据
- 通过 OpenAI 兼容接口使用 vLLM、Ollama 等自托管模型
- 在应用中处理带 thinking 内容的推理模型输出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Elixir LangChain enables Elixir applications to integrate AI services and self-hosted models into an application.
> L27: **LangChain** is short for Language Chain. An LLM, or Large Language Model, is the "Language" part. This library ma
> L139: The central module in this library is `LangChain.Chains.LLMChain`. Most other pieces are either inputs to this, or

## 星数曲线

```mermaid
xychart-beta
    title "brainlid/langchain 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-16"]
    y-axis "stars" 1214 --> 1221
    line [1216, 1217, 1216, 1215, 1216, 1217, 1219, 1218, 1219, 1220, 1220]
```

2026-11-17 1,216 → 2026-12-16 1,220（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4b027134697c` · [字段定义](../../DATASET.md)*
