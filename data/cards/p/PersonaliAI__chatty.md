# PersonaliAI/chatty

⭐ 31 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/PersonaliAI/chatty) · [官网](https://chatty.personaliai.com) · 组织维护 · 中文 README

**自托管的 AI 客服系统：Zendesk/Intercom 开源替代**

面向商店与企业的开源可自托管客服平台：基于自有文档的 RAG 问答、7 渠道消息接入（WhatsApp/Instagram/TikTok/Telegram/SMS/邮件等）、可嵌入聊天 Widget、共享收件箱与一键人工接管、LiveKit 实时语音、潜客捕获、Google 日历会议预订及 WooCommerce 同步。内置 81 工具 FastMCP 服务器，可通过 Claude Desktop/Cursor 等操作整个仪表盘。部署为 Docker 容器，认证/存储/实时依赖 Supabase 托管服务，LLM 采用 BYOK（默认免费档 Gemini，可选 OpenAI/Anthropic/OpenRouter/Groq）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 渠道全渠道接入与 SSE 实时人工接管收件箱
- pgvector + HNSW 混合检索的 RAG 知识库，支持 PDF/DOCX/CSV/网页爬取
- 81 工具 FastMCP 服务器（OAuth 2.0 PKCE / API Keys）
- LiveKit WebRTC 双向语音 Agent 与 BYOK 多模型加密密钥

## 适用场景

- 把网站/WhatsApp/Slack 的客服问答交给基于自家文档训练的 AI Bot
- 需要自托管且保留对话数据所有权的客服系统
- 在客服流程中自动化潜客录入与会议预约
- 通过 MCP 让 AI Agent 代管整个客服仪表盘

## 场景标签

`聊天机器人` `RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: ### Open-source AI agent trained on your store and content. Answers customer questions, captures leads, and books m
> L21: Chatty is an open-source, self-hostable **Zendesk and Intercom alternative** for stores and modern businesses that 
> L47: Every hosted chatbot SaaS charges per-seat or per-message and holds your conversation data. Chatty is open-core: ru

## 星数曲线

```mermaid
xychart-beta
    title "PersonaliAI/chatty 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 23 --> 32
    line [24, 25, 26, 27, 28, 29, 31, 31]
```

2026-12-03 24 → 2027-01-02 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1bd376067779` · [字段定义](../../DATASET.md)*
