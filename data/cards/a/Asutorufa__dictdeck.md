# Asutorufa/dictdeck

⭐ 73 · Rust · 推送 2026-12-09 · [GitHub](https://github.com/Asutorufa/dictdeck) · 个人维护 · 中文 README

**自托管 AI 词典与翻译应用，含生词本、记忆卡与 Telegram bot**

自托管的 AI 词典、翻译与词汇闪卡应用：内置词典查询（Weblio、コトバンク、沪江、Google Translate）配合流式 LLM 词语解释，提供 Master-Detail 生词本与带拖动手势的复习闪卡。分发形态包括 Web 应用、Chrome/Firefox/Safari 浏览器扩展、Rust CLI、Telegram bot，以及部署在 Cloudflare Workers 上的 bot/HTTP API/MCP 服务器（支持 OAuth 2.1 与静态 token 授权）。LLM 供应商需自行配置；Safari 打包依赖 macOS 的 Xcode 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web 查词、生词本、复习闪卡三合一的自托管词典应用
- 接入多 LLM 供应商的流式解释，含思考过程折叠显示
- 浏览器扩展划词翻译并一键存入生词/语法本
- 暴露 Streamable HTTP MCP 端点，支持 OAuth 2.1 接入

## 适用场景

- 自学日语时查词、记生词并用闪卡复习
- 在网页上划词翻译并保存到自己的生词本
- 把词典能力通过 MCP 接入 Claude Code 等客户端
- 通过 Telegram bot 随时查词并定时提醒复习

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: DictDeck is a self-hosted AI dictionary, translator, and vocabulary flashcard app.
> L6: It brings together built-in dictionaries, streaming LLM explanations (OpenAI, Gemini, Vertex AI, Anthropic, Workers 
> L15: - **Dictionary Desk**: Look up words and sentences across built-in dictionaries (Weblio, コトバンク, Hujiang, Google Tra

## 星数曲线

```mermaid
xychart-beta
    title "Asutorufa/dictdeck 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-11-11 73 → 2026-12-10 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5e9c449a8ce9` · [字段定义](../../DATASET.md)*
