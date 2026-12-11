# aiandautomations/fusterai

⭐ 24 · PHP · MIT · 推送 2026-12-05 · [GitHub](https://github.com/aiandautomations/fusterai) · [官网](https://fusterai.com/) · 组织维护

**自托管开源 AI 帮助台与工单系统，供客服团队使用**

基于 Laravel 12 + React 19 + Inertia 的自托管帮助台/工单系统，覆盖共享收件箱（IMAP/SMTP）、可嵌入在线聊天、WhatsApp Business、客户自助门户、REST API 与 webhook 等渠道；每个新工单可基于 pgvector RAG 知识库生成 AI 回复草稿，并自动打标签与优先级、按需生成摘要。内置 MCP 服务器让外部 agent 读写工单。MIT 许可、无按席位收费，不配置 API key 时除 AI 外功能完整可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 回复草稿基于知识库 RAG（pgvector）流式生成
- 内置 MCP 服务器，外部 agent 可读取/更新工单
- 支持邮箱、在线聊天、WhatsApp、客户门户等多渠道
- 模块机制扩展（SLA、CSAT、路由、客户门户）

## 适用场景

- 企业自托管客服工单系统，数据留在自己服务器
- 客服团队用 AI 草稿加速工单回复与分类
- 通过 WhatsApp 与网站聊天组件接入客户咨询
- 让 Claude/Cursor 等 agent 通过 MCP 操作工单

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **FusterAI is a free, open-source helpdesk and ticketing system with AI built in.** Shared inboxes, live chat, Whats
> L17: - **AI in the core, not a paid add-on.** Every new ticket gets an AI reply draft (using your knowledge base), autom
> L179: Yes. Leave the API key empty and AI features stay off; the rest of the helpdesk works fully.

## 星数曲线

```mermaid
xychart-beta
    title "aiandautomations/fusterai 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-11"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-29 23 → 2026-12-11 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8a79ec032ae1` · [字段定义](../../DATASET.md)*
