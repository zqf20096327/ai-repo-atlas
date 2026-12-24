# abhinavxd/libredesk

⭐ 5,712 · Go · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/abhinavxd/libredesk) · [官网](https://libredesk.io) · 个人维护

**开源自托管客服系统：单二进制提供邮件/在线聊天/WhatsApp 工单**

以单个二进制分发的自托管客服支持软件，覆盖共享收件箱（邮件、在线聊天、WhatsApp via Meta Cloud API）、可发布多语言知识库的帮助中心、规则自动化、宏、自动分配、SLA、CSAT 与分析、角色权限/SSO、API 与 webhook。AI 为功能模块：基于自有知识库回答聊天提问并在需要时转人工的 AI 助手，以及在收件箱内起草回复、总结会话的 Agent copilot。后端 Go、前端 Vue.js 3，提供 Railway 一键部署、Docker 与二进制三种安装方式，依赖 Postgres 与 Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制分发，含邮件/在线聊天/WhatsApp 共享收件箱
- AI 助手基于知识库回答聊天并可转人工，copilot 支持起草回复与会话总结
- 自动化规则、宏、自动分配、SLA 与 CSAT 分析
- 角色权限、SSO（Google/Microsoft/OIDC）、API 与 webhook

## 适用场景

- 团队在一处处理邮件、网站聊天与 WhatsApp 客服会话
- 搭建带多语言知识库的自托管帮助中心
- 用自动化规则与 SLA 管理工单分配和响应时效

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14:  Open source, self-hosted customer support software for email, live chat, and WhatsApp. Distributed as a single bin
> L32: - **AI assistant:** Answer live chat questions using your knowledge base and hand conversations to an agent when ne
> L33: - **Agent copilot:** Draft replies, summarize conversations, and find answers without leaving the inbox.

## 星数曲线

```mermaid
xychart-beta
    title "abhinavxd/libredesk 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2950 --> 5963
    line [3201, 3216, 3221, 3224, 3227, 3230, 3234, 3246, 3249, 3258, 3264, 3266, 3270, 3284, 3411, 3658, 3777, 4347, 5256, 5330, 5408, 5441, 5469, 5553, 5674, 5698, 5712]
```

2026-11-25 3,201 → 2026-12-24 5,712（+2,511）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `be1142df511f` · [字段定义](../../DATASET.md)*
