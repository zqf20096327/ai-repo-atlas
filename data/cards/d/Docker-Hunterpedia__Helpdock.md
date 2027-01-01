# Docker-Hunterpedia/Helpdock

⭐ 50 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Docker-Hunterpedia/Helpdock) · [官网](https://helpdock.oday-bakkour.com) · 组织维护

**开源自托管客服平台：工单、帮助中心、在线聊天与知识库 AI**

NestJS 构建的自托管客服平台，一次部署支持多品牌：工单系统含 SLA、业务时间、自动化规则与宏；帮助中心按品牌独立域名发布，支持英文与阿拉伯语及 RTL 布局；聊天组件通过 WebSocket 实时接入，另有 Email、Telegram、WhatsApp、Messenger、Instagram、Web 表单与 REST API 等渠道统一进同一工单池。AI 部分仅基于品牌知识库回答并引用来源，知识库无法回答时转人工。面向需要数据留存在自有服务器的客服团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多品牌隔离：Postgres 行级安全强制 brand_id 隔离
- AI 仅从知识库回答、引用来源并支持转人工
- Email/Telegram/WhatsApp/Messenger/Instagram/聊天组件/Web 表单/REST API 八种渠道统一工单
- Zendesk、Freshdesk、Zoho Desk 导入器与 CSV 手动映射迁移

## 适用场景

- 自托管替代商业客服工单系统并迁移历史数据
- 一个服务器同时服务多个品牌站点
- 搭建中英/阿双语帮助中心与聊天组件
- 让 AI 仅基于自有知识库回复客户咨询

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Self-hosted customer support: ticketing, a help center, a live chat widget and grounded AI, in one deploy that ser
> L32: - **AI that stays inside your knowledge.** The assistant answers only from the brand's knowledge base, cites its so
> L76: - Any provider pi-ai supports, by API key or subscription, or any OpenAI-compatible server such as Ollama or vLLM. 

## 星数曲线

```mermaid
xychart-beta
    title "Docker-Hunterpedia/Helpdock 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 47, 48, 50, 50]
```

2026-12-03 44 → 2027-01-01 50（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `5a46cd59f9cc` · [字段定义](../../DATASET.md)*
