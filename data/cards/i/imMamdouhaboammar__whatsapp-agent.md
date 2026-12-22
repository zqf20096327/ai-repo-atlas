# imMamdouhaboammar/whatsapp-agent

⭐ 3 · TypeScript · MPL-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/imMamdouhaboammar/whatsapp-agent) · [官网](https://immamdouhaboammar.github.io/whatsapp-agent/) · 个人维护

**无浏览器 WhatsApp AI 客服代理与 CRM，支持自动驾驶/副驾驶/人工三模式**

基于 Baileys WebSocket 的无浏览器 WhatsApp 代理：内置 CRM（管线、标签、自动化、webhooks）、145 个 MCP 工具的 stdio 服务器、多模型回退（Gemini 系列经 Vertex AI gcloud 或 API key）、语音笔记转写与合成、阿英双语记忆检索（含方言预设）、发送限速与审计台账。运行时用 SQLite WAL，可选 PostgreSQL 学习记忆与 Redis 缓存；React 19 Web 控制台提供 SSE 实时流。需 Bun ≥1.4 与已认证的 gcloud，非生产就绪声明以实现状态文档为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 145 个工具的原生 stdio MCP 服务器，可接入 Claude Desktop/Cursor/Gemini CLI
- 多模型回退链：429/5xx 自动切换，401/403 失败关闭
- Autopilot/Copilot/Human 三种节制模式，含 never-claim-human 不变量
- 阿英双语记忆规范化与埃/海湾/黎凡特/MSA 方言预设

## 适用场景

- WhatsApp 上自动回复客户咨询并管理销售管线
- 用 Claude Desktop/Cursor 通过 MCP 读写 WhatsApp 聊天记录
- 阿拉伯语/英语双语客服场景的自动应答

## 场景标签

`聊天机器人` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L10: - **Multi-model fallback**: Full support for Google Gemini 4 generation (`gemini-4-carbon`, `gemini-4-argon`, `gemi
> L18: - **Model Context Protocol (MCP) & Runtime Attach**: Native stdio MCP server exposing 145 tools alongside an author
> L21: - **CRM & Executive Autopilot**: Built-in CRM store (pipeline stages, tags, quick replies, automations, webhooks, s

## 星数曲线

```mermaid
xychart-beta
    title "imMamdouhaboammar/whatsapp-agent 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4341e12802b0` · [字段定义](../../DATASET.md)*
