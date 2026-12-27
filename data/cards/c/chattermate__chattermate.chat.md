# chattermate/chattermate.chat

⭐ 212 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/chattermate/chattermate.chat) · [官网](https://chattermate.chat) · 组织维护

**开源 AI 客服机器人平台：AI 应答+人工接管，全渠道收件箱**

ChatterMate 是开源 AI 客服平台：基于知识库 7x24 应答，复杂会话移交人工的共享收件箱，覆盖网页、WhatsApp、Instagram、Messenger、Telegram、Slack、SMS 和邮件渠道。提供 AI 线索捕获（可推送 HubSpot/Pipedrive）、AI 生成的帮助中心、MCP 工具调用、拖拽式工作流构建、AI 工单（分级 L1-L3 自治，SQL 连接器只读校验）。模型自带 API key 可选 OpenAI/Anthropic/Gemini 等，或任何 OpenAI 兼容端点。可用托管服务或自托管；Live Sessions 为托管付费附加项，不含在开源版中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多渠道共享收件箱，AI 与人工会话统一处理，支持人工接管与内部备注
- Bring-your-own LLM：OpenAI、Anthropic、Gemini、Mistral、Grok、DeepSeek、Groq 或任意 OpenAI 兼容端点
- MCP 工具接入：HTTP/SSE/stdio 连接任意 MCP 服务器，代理可在会话中调用
- AI 工单三级自治（L1 调查/L2 建议方案/L3 自动回复关闭），SQL 连接器 AST 级只读限制

## 适用场景

- 电商/SaaS 将常见咨询交给 AI，复杂问题转人工坐席
- 在 Shopify 或 WordPress 站点接入客服聊天组件
- 将知识库转为公开的 AI 帮助中心
- 从支持对话中捕获并筛选销售线索同步到 CRM

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: > **Open-source AI customer support platform with human handoff.** ChatterMate is an open source AI chatbot that an
> L49: |🧠 **Multi-Model AI Support**|Choose your AI provider — **OpenAI**, **Anthropic (Claude)**, **Google Gemini**, **Mi
> L53: |🎫 **AI Ticketing**|Native tickets raised straight from chat, then **auto-triaged and investigated by AI** — it for

## 星数曲线

```mermaid
xychart-beta
    title "chattermate/chattermate.chat 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 178 --> 215
    line [181, 183, 186, 188, 189, 190, 192, 193, 194, 196, 198, 199, 200, 202, 203, 204, 205, 206, 208, 210, 211, 212]
```

2026-11-28 181 → 2026-12-27 212（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4775d8c47e78` · [字段定义](../../DATASET.md)*
