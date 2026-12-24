# marceloeatworld/clopinette-ai

⭐ 29 · TypeScript · 推送 2026-12-12 · [GitHub](https://github.com/marceloeatworld/clopinette-ai) · [官网](https://clopinette.app) · 个人维护

**部署在 Cloudflare Workers 的个人 AI agent，多平台机器人**

以 Cloudflare Workers + Durable Objects 运行的 TypeScript AI agent：每用户一个隔离 DO，内置 5 层记忆（MEMORY.md/USER.md、FTS5+Vectorize 混合检索）、技能目录安装、14 种人格预设、codemode、并行的网络研究子代理。通过 Telegram/WhatsApp/Discord/Webhook/MCP 接入，提供图像生成、TTS、语音转录与文档 RAG。部署需 Cloudflare Workers 付费计划与 Bun/Wrangler。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每用户独立 Durable Object：自有 SQLite、记忆文件与技能
- BYOK 接入 13 家模型服务商（经 Cloudflare AI Gateway）
- Skills Hub 安装技能前扫描 prompt-injection/数据外泄结构
- 异步子代理：Cloudflare Workflows 并行研究并自动合成回复

## 适用场景

- 在 Telegram/Discord/WhatsApp 上运行一个跨平台共享记忆的个人助手
- 对上传的 PDF/DOCX/XLSX 文档做 RAG 问答
- 让子代理并行做网络深度研究并自动汇总回复

## 场景标签

`AI 助手` `RAG` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L3: Cloudflare-native AI agent with persistent memory, a built-in skills hub, multimodal I/O, and Telegram / WhatsApp / 
> L35: - **BYOK** — bring your own key across 13 providers (OpenAI, Anthropic, Google AI Studio, Groq, xAI/Grok, Mistral, 

## 星数曲线

```mermaid
xychart-beta
    title "marceloeatworld/clopinette-ai 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-13", "2026-12-24"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 29]
```

2026-11-25 28 → 2026-12-24 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e392ef6038d4` · [字段定义](../../DATASET.md)*
