# openwaka/openwaka

⭐ 289 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/openwaka/openwaka) · [官网](https://go.openwaka.com/github) · 组织维护 · 中文 README

**自托管团队 AI 员工：接入 Slack/WhatsApp/Telegram 执行任务**

面向团队的 AI 员工应用，部署后可通过 Slack、WhatsApp、Telegram、iMessage 与网页对话向其指派任务。核心机制：共享技能与 Docs 团队级复用、破坏性操作需成员在聊天中审批、定时任务、团队/个人/频道记忆、OpenConnector 应用集成与外部数据 API。部署路径为 Vercel（声明的唯一生产主机）或 Docker Compose；AI 回复依赖 Vercel AI Gateway API key，多团队托管需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Slack/WhatsApp/Telegram/iMessage/网页多渠道对话与审批
- 1700+ 应用集成（OpenConnector）与 6000+ 外部数据 API
- 内置 Office/PDF 技能、定时任务与团队/个人记忆
- Vercel 一键部署或 Docker Compose 本地运行

## 适用场景

- 在 Slack 里让 AI 员工汇总线程并定时跟进待办
- 每周自动生成 Stripe 与广告支出对比报告
- 客服场景匹配工单与订单并起草回复待审批

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Hi, I’m Waka, your team’s AI employee. Hire me where your team works and connect your apps.
> L99: - **Models** — Any model on Vercel AI Gateway, set with `WAKA_MODEL`. The default is Claude Sonnet 5.5. Optionally 
> L138: |Try the full stack on my own machine|**Run with Docker Compose** to start the app, the database, storage and the 

## 星数曲线

```mermaid
xychart-beta
    title "openwaka/openwaka 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 56 --> 310
    line [77, 144, 235, 258, 266, 271, 282, 289]
```

2026-12-16 77 → 2026-12-23 289（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e3fe4b1eb001` · [字段定义](../../DATASET.md)*
