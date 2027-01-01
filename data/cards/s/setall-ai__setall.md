# setall-ai/setall

⭐ 314 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/setall-ai/setall) · [官网](https://go.openwaka.com/github) · 组织维护 · 中文 README

**开源 AI 员工：接入 Slack/WhatsApp/Telegram 完成团队任务**

Setall 是面向团队的 AI 员工应用：用户在 Slack 线程、WhatsApp、Telegram、iMessage 或 Web 聊天中下达任务，由 agent 执行并回传结果。机制上以团队为单位共享技能、文档与已连接应用，支持定时自动化、文件沙箱执行脚本、团队/个人/频道记忆，以及对外发消息、付款、删除等不可逆操作的人工审批。开源版生产部署仅支持 Vercel，也可用 Docker Compose 本地运行全栈；自托管需 OOMOL API key（集成）与 AISA_API_KEY（外部数据），AI 回复依赖 Vercel AI Gateway。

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

- Web/Slack/WhatsApp/Telegram/iMessage 多渠道对话与任务交付
- 默认审批机制：外部消息、付款、永久删除等操作需成员确认
- 1,700+ 应用集成（OpenConnector）与 6,000+ 外部数据 API
- 团队技能库、记忆系统与定时/ webhook 触发的自动化

## 适用场景

- 每周一自动汇总 Stripe 收入与 Google Ads 花费并发回 Slack
- 客服团队匹配工单与订单、按退货政策起草回复后人工审批
- 市场团队对比竞品价格与广告素材并更新团队文档
- 销售团队筛选潜在客户并生成跟进邮件草稿

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Hi, I’m Setall, your team’s AI employee. Hire me where your team works and connect your apps.
> L40: Mention Setall in a Slack thread or send a direct message on WhatsApp, Telegram or iMessage. Setall brings the resu
> L99: - **Models** — Any model on Vercel AI Gateway, set with `WAKA_MODEL`. The default is Claude Sonnet 5.6. Optionally 

## 星数曲线

```mermaid
xychart-beta
    title "setall-ai/setall 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 312 --> 315
    line [313, 314]
```

2026-12-31 313 → 2027-01-01 314（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fa6fe68c563b` · [字段定义](../../DATASET.md)*
