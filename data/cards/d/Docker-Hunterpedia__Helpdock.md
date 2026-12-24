# Docker-Hunterpedia/Helpdock

⭐ 47 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Docker-Hunterpedia/Helpdock) · [官网](https://helpdock.oday-bakkour.com) · 组织维护

**自托管客服平台：工单/帮助中心/聊天挂件/知识库AI，多品牌单部署**

自托管的开源客户支持平台，把工单系统（SLA、自动化规则、宏）、帮助中心（中英阿三语、RTL 布局）、聊天挂件与基于知识库的 AI 答案整合进一次 Docker Compose 部署，通过 Postgres 行级安全支持多品牌隔离。渠道覆盖 Email/Telegram/WhatsApp/Messenger/Instagram/Web 表单/REST API。面向需要将客服数据留在自有服务器、且服务于多品牌/多语言的团队。AI 功能默认关闭，需品牌管理员开启，且仅在自有知识库内作答并引用来源。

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

- 多品牌单部署，Postgres 行级安全实现租户隔离
- AI 仅从品牌知识库作答并引用来源，无法回答时转人工
- 渠道统一进同一工单流：Email、Telegram、WhatsApp、Meta 系、挂件、REST API
- 英/阿双语界面与 RTL 布局，附 Zendesk/Freshdesk/Zoho Desk 导入器

## 适用场景

- 把多品牌客服工单、帮助中心与聊天挂件部署在自己的服务器上
- 让 AI 客服仅基于公司知识库回答并自动引用来源
- 从 Zendesk/Freshdesk 迁移历史工单数据
- 同时服务英语与阿拉伯语客户

## 场景标签

`RAG` `文档问答` `聊天机器人` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L3: **Self-hosted customer support: ticketing, a help center, a live chat widget and grounded AI, in one deploy that ser
> L32: - **AI that stays inside your knowledge.** The assistant answers only from the brand's knowledge base, cites its so
> L76: - Any provider pi-ai supports, by API key or subscription, or any OpenAI-compatible server such as Ollama or vLLM. 

## 星数曲线

```mermaid
xychart-beta
    title "Docker-Hunterpedia/Helpdock 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 48
    line [39, 41, 43, 44, 45, 46, 47, 47]
```

2026-11-25 39 → 2026-12-24 47（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `7e5eb41eedbb` · [字段定义](../../DATASET.md)*
