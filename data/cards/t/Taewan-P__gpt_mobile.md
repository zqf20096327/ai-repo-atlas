# Taewan-P/gpt_mobile

⭐ 1,302 · Kotlin · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Taewan-P/gpt_mobile) · 个人维护

**同时对比多个 LLM 回答的 Android 聊天客户端**

面向 Android 的 BYOK（自带 API key）AI 聊天应用：一次提问可同时获取多个模型的回答，支持 OpenAI、Anthropic、Google、Groq、Ollama 等平台，可自定义 temperature、top p、system prompt、自定义 API URL 与模型。0.8.0 起提供可选的 per-profile agent 工具：原生 tool calling、网页搜索（Firecrawl/Perplexity/Exa）与 MCP Streamable HTTP 服务器。聊天记录仅存本地，凭据经 Android Keystore 加密。通过 F-Droid、Google Play 与 GitHub Releases 分发，100% Kotlin + Jetpack Compose 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次对话同时调用多个模型并排获取回答
- 可选 agent 工具：tool calling、网页搜索、MCP 服务器接入
- 凭据用 Android Keystore 加密，聊天记录仅存本地
- Material You UI，支持深色模式与动态主题

## 适用场景

- 同时向 GPT/Claude/Gemini 提问并对比回答质量
- 用自有 API key 在手机上接入自建 Ollama 服务
- 为对话配置搜索或 MCP 工具增强回答

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: ## Multi-provider AI chat and optional on-device agents for Android.
> L16: - **Chat with multiple models at once**

## 星数曲线

```mermaid
xychart-beta
    title "Taewan-P/gpt_mobile 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1280 --> 1304
    line [1282, 1283, 1285, 1288, 1287, 1291, 1292, 1290, 1292, 1294, 1293, 1295, 1298, 1299, 1302, 1301, 1302, 1302]
```

2026-11-29 1,282 → 2026-12-28 1,302（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6d8be2825c4e` · [字段定义](../../DATASET.md)*
