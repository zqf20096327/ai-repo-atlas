# openwaka/openwaka

⭐ 235 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/openwaka/openwaka) · [官网](https://go.openwaka.com/github) · 组织维护 · 中文 README

**团队共享的开源 AI 员工：接入 Slack/WhatsApp/Telegram 执行任务**

面向团队的开源 AI 员工系统，以单一实例服务整个团队而非个人机器人：成员在 Slack、WhatsApp、Telegram 或网页端与 Waka 对话，Waka 执行任务后将结果送回同一会话。机制上包含审批门控（发送、删除、付费等破坏性操作需成员确认）、团队/个人/频道三级记忆、定时任务、沙箱脚本运行，以及经 OpenConnector 的 1,700+ 应用集成与 6,000+ 外部数据 API。自托管需 OOMOL 与 AIsa 的 API key，生产部署仅支持 Vercel，本地可经 Docker Compose 试用。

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

- 审批门控：发送、删除、付费与定时任务默认等待成员确认
- 1,700+ 应用集成（OpenConnector）与 6,000+ 外部数据 API
- 团队/个人/频道三级记忆与团队技能系统
- 支持网页、Slack、WhatsApp、Telegram 四端会话

## 适用场景

- 每周一自动生成 Stripe 收入与 Google Ads 支出对比报告到 Slack
- 客服团队匹配 Zendesk 工单与 Shopify 订单并起草回复
- 市场团队做品牌与竞品的价格、广告素材调研

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Hi, I’m Waka, your team’s AI employee. Hire me where your team works and connect your apps.
> L22: - **One AI employee per team, not one bot per person.** Skills, Docs, files and connected apps are set up once, and
> L122: App integrations are powered by OpenConnector, the open source connector gateway from OOMOL. OpenWaka uses OOMOL's

## 星数曲线

```mermaid
xychart-beta
    title "openwaka/openwaka 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 62 --> 250
    line [77, 144, 235]
```

2026-12-16 77 → 2026-12-18 235（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b6d5e1a994c6` · [字段定义](../../DATASET.md)*
