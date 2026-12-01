# Docker-Hunterpedia/Helpdock

⭐ 44 · TypeScript · AGPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/Docker-Hunterpedia/Helpdock) · [官网](https://helpdock.oday-bakkour.com) · 个人维护

**自托管客服平台：工单、帮助中心、聊天挂件与知识库问答**

基于 NestJS + PostgreSQL(pgvector) 的开源客服平台，单个 Docker Compose 部署支持多品牌（多租户，Postgres 行级安全隔离）。功能涵盖工单与 SLA、IMAP/Meta API/REST API 多渠道接入、每品牌独立知识库帮助中心（英/阿双语 RTL）、AI 助手仅基于品牌知识库作答并引用来源，无法回答时转人工。各 AI 模式默认关闭，由管理员逐品牌开启，调用前执行 PII 脱敏与提示注入过滤，并有预算与成本记录。AGPL-3.0 许可，要求 2 vCPU / 4 GB 内存及 S3 兼容存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 仅从品牌知识库作答、引用来源、低置信度转人工
- 八种渠道（Email/Telegram/WhatsApp/Messenger/Instagram/挂件/表单/REST API）汇入同一工单台
- 多品牌租户隔离由 Postgres 行级安全强制执行
- 提供 Zendesk/Freshdesk/Zoho Desk 导入器与双语迁移向导

## 适用场景

- 自托管替代商业客服平台并迁移历史工单
- 一套部署服务多个品牌站点，各配独立帮助中心与挂件
- 让客服 AI 仅基于自有文档回答并附引用
- 面向英语与阿拉伯语双语客户的客服运营

## 场景标签

`AI 助手` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: **Self-hosted customer support: ticketing, a help center, a live chat widget and grounded AI, in one deploy that ser
> L72: - **Answers only from your knowledge**: help center articles, uploaded PDF and DOCX files, crawled websites, Notion
> L120: You need a Linux server with Docker Engine and the Compose v2 plugin, 2 vCPU and 4 GB of memory, two DNS names poi

## 星数曲线

```mermaid
xychart-beta
    title "Docker-Hunterpedia/Helpdock 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-01"]
    y-axis "stars" 19 --> 46
    line [32, 34, 36, 21, 38, 39, 41, 43, 44, 44]
```

2026-10-29 32 → 2026-12-01 44（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ffb6d26bbefc` · [字段定义](../../DATASET.md)*
