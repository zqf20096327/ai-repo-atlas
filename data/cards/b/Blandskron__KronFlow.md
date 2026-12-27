# Blandskron/KronFlow

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Blandskron/KronFlow) · [官网](https://blandskron.github.io/KronFlow/) · 组织维护

**开源多租户 WhatsApp CRM 平台，含 RAG 与人工监督**

Blandskron 开发的开源多租户 CRM 平台（前称 Flowkron），集中管理 WhatsApp 对话、联系人与商机管线，提供带企业上下文（RAG）的 AI 提案与 Human-in-the-Loop 治理。架构为 FastAPI 后端多服务（operational、agent、bff、mail、baileys）加 Angular 21 前端，每租户使用独立 PostgreSQL schema，含哈希链审计、保留策略与 GDPR 类操作流程。本地用 Docker Compose 启动，本地 agent 响应与 WhatsApp 连接无需外部凭证；接入 Groq 需配置 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户 schema-per-tenant PostgreSQL 18 隔离与哈希链审计
- RAG + HITL：来源追踪、操作审批（at-most-once）、人工接管会话
- WhatsApp 通过 Baileys 扫码配对，记录同意/退订
- Docker Compose 一键启动标准与演示部署，本地模式免外部凭证

## 适用场景

- 集中管理企业的 WhatsApp 客户对话与商机跟进
- 在 RAG 引用企业资料生成提案时保留人工审批环节
- 为多公司/多团队提供数据隔离的 CRM 部署
- 本地部署并通过 MCP/Webchat 暴露 agent 能力

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: **KronFlow** (anteriormente *Flowkron*) es una plataforma CRM inteligente, modular y multi-tenant open source de **B
> L115: - **IA / RAG:** configura `GROQ_API_KEY` en tu `.env` privado y recrea `agent` para usar Groq con `CHAT_PROVIDER=a

## 星数曲线

```mermaid
xychart-beta
    title "Blandskron/KronFlow 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 23
    line [13, 14, 15, 16, 17, 22, 18, 20, 21, 21]
```

2026-12-03 13 → 2026-12-27 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bffe2385d5c1` · [字段定义](../../DATASET.md)*
