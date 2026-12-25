# Docker-Hunterpedia/Helpdock

⭐ 47 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Docker-Hunterpedia/Helpdock) · [官网](https://helpdock.oday-bakkour.com) · 组织维护

**自托管客服平台：工单、帮助中心、聊天组件与知识库 AI**

自托管的开源客服平台，单次部署支持多品牌，提供工单与 SLA 管理、多渠道接入（邮件、Telegram、WhatsApp、Messenger、Instagram、聊天组件、Web 表单、REST API）、每品牌独立的知识库帮助中心，以及仅基于品牌知识库作答、引用来源、无法回答时转人工的 AI 助手。管理端、帮助中心与组件支持英文和阿拉伯文（RTL 布局）。AGPL-3.0 许可，通过 Docker Compose 部署，需 2 vCPU 与 4 GB 内存的服务器及 S3 兼容存储。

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

- 多渠道工单汇聚：邮件、Telegram、WhatsApp、Messenger、Instagram、聊天组件、REST API
- Grounded AI：仅从知识库作答、引用来源、置信度低于阈值时转人工
- 单次部署多品牌，Postgres 行级安全隔离租户
- 提供 Zendesk、Freshdesk、Zoho Desk 导入器与双语迁移向导

## 适用场景

- 用自有服务器替代 Zendesk/Freshdesk 管理客服工单
- 面向英语与阿拉伯语用户运营多品牌帮助中心与聊天组件
- 让 AI 只基于自有知识库回答客户问题并保留人工兜底

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Self-hosted customer support: ticketing, a help center, a live chat widget and grounded AI, in one deploy that ser
> L32: - **AI that stays inside your knowledge.** The assistant answers only from the brand's knowledge base, cites its so
> L76: - Any provider pi-ai supports, by API key or subscription, or any OpenAI-compatible server such as Ollama or vLLM. 

## 星数曲线

```mermaid
xychart-beta
    title "Docker-Hunterpedia/Helpdock 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-25"]
    y-axis "stars" 38 --> 48
    line [39, 41, 43, 44, 45, 46, 47, 47]
```

2026-11-26 39 → 2026-12-25 47（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9ef54e55f135` · [字段定义](../../DATASET.md)*
