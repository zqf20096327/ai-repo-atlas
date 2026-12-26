# openwaka/openwaka

⭐ 298 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/openwaka/openwaka) · [官网](https://go.openwaka.com/github) · 组织维护

**开源自托管 AI 员工：在 Slack/WhatsApp/Telegram 中接任务并交付结果**

OpenWaka 定位为团队共享的 AI 员工（自称 Viktor 的开源替代）：技能、文档、文件与应用连接一次配置全队共用。用户在 Web 聊天或 Slack/WhatsApp/Telegram/iMessage 中下达任务，Waka 完成后回到同一会话交付。关键机制包括：破坏性操作与发送需成员在聊天中批准、团队/个人/频道三级记忆、可从聊天创建的技能、定时任务，以及通过 OpenConnector 接入 1,700+ 应用与 6,000+ 外部数据 API。限制：生产部署仅支持 Vercel，需 AI Gateway key 与 OOMOL/AIsa API key，单一部署托管多团队需商业许可。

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

- Web/Slack/WhatsApp/Telegram/iMessage 多渠道接入，团队成员共享同一 AI 员工配置
- 出站与破坏性操作、非只读 MCP 工具、超预算查询需成员聊天内批准
- 内置 Word/Excel/PPT/PDF 技能及广告库、B2B 线索、竞品站点等研究方向
- 通过 OpenConnector 连接 1,700+ 应用，通过 AIsa 接入 6,000+ 外部数据 API

## 适用场景

- 每周一在 Slack 自动汇总上周 Stripe 支付与 Google Ads 花费报告
- 在 WhatsApp 里做竞品调研并生成带引用来源的 PDF
- 把 Zendesk 工单匹配 Shopify 订单，起草回复后等人工批准再发送
- 把一次客户启动流程沉淀为团队技能，新客户自动生成 30 天计划文档

## 场景标签

`AI 助手` `聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Hi, I’m Waka, your team’s AI employee. Hire me where your team works and connect your apps.
> L22: - **One AI employee per team, not one bot per person.** Skills, Docs, files and connected apps are set up once, and
> L99: - **Models** — Any model on Vercel AI Gateway, set with `WAKA_MODEL`. The default is Claude Sonnet 5.6. Optionally 

## 星数曲线

```mermaid
xychart-beta
    title "openwaka/openwaka 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 55 --> 320
    line [77, 144, 235, 258, 266, 271, 282, 289, 292, 294, 298]
```

2026-12-16 77 → 2026-12-26 298（+221）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7a2f17e6575e` · [字段定义](../../DATASET.md)*
