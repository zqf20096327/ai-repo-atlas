# Docker-Hunterpedia/Helpdock

⭐ 44 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/Docker-Hunterpedia/Helpdock) · [官网](https://helpdock.oday-bakkour.com) · 组织维护

**开源自托管客服平台：工单、帮助中心、聊天挂件与知识库问答**

一个多品牌（multi-tenant）客户支持平台，单次 Docker Compose 部署即可提供工单系统（SLA、自动化规则、宏）、多语言帮助中心、实时聊天挂件与基于自有知识库的 AI 回答。AI 回答仅引用品牌知识库（文章、PDF/DOCX、爬取网页、Notion、Google Drive）并标注来源，置信度不足时转人工；支持坐席辅助、AI 工单分派与语音转写。英语/阿拉伯语双语，含 RTL 布局。定位为 Zendesk/Freshdesk/Zoho Desk 的自托管替代，AGPL-3.0 许可，要求 2 vCPU/4GB 的 Linux 主机与 S3 存储桶。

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

- AI 回答仅限品牌知识库并引用来源，无答案时转人工
- Email/Telegram/WhatsApp/Messenger/Instagram/挂件/Web 表单/REST API 多渠道汇入同一工单池
- 每品牌独立收件箱、域名、帮助中心与 AI 知识，Postgres 行级安全隔离
- 提供 Zendesk/Freshdesk/Zoho Desk 导入器与人工 CSV 映射

## 适用场景

- 企业自托管多品牌客服工单系统
- 基于自有帮助中心文档给访客提供有出处的 AI 问答
- 从 Zendesk/Freshdesk 迁移历史工单数据
- 搭建英阿双语的帮助中心与聊天挂件

## 场景标签

`文档问答` `RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **Self-hosted customer support: ticketing, a help center, a live chat widget and grounded AI, in one deploy that ser
> L32: - **AI that stays inside your knowledge.** The assistant answers only from the brand's knowledge base, cites its so
> L120: You need a Linux server with Docker Engine and the Compose v2 plugin, 2 vCPU and 4 GB of memory, two DNS names poi

## 星数曲线

```mermaid
xychart-beta
    title "Docker-Hunterpedia/Helpdock 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-07"]
    y-axis "stars" 19 --> 46
    line [21, 38, 39, 41, 43, 44, 44]
```

2026-11-07 21 → 2026-12-07 44（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `db2f26f1177b` · [字段定义](../../DATASET.md)*
