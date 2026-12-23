# iPythoning/b2b-sdr-hermes-skill

⭐ 48 · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/iPythoning/b2b-sdr-hermes-skill) · [官网](https://pulseagent.io) · 个人维护

**面向 B2B 外贸企业的 AI 销售开发代表技能，运行于 Hermes Agent**

作为 Hermes Agent 的技能安装，覆盖外贸销售流程的八个阶段：网络搜索发现潜在买家、从 WhatsApp/Email/Telegram 入站消息自动建档、BANT 资质评估对话、公司与决策人调研、报价生成、4 次触达的冷邮件序列，以及 7 个预配置的 cron 例程（新线索检查、停滞预警、报价跟进、周报等）。CRM 支持 Google Sheets/Notion/JSON 文件/HubSpot 四种后端。要求 Hermes Agent v0.7.0+，WhatsApp 通道需先行配对，邮件需 SMTP 或 agentmail 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 阶段销售流水线：线索发现、建档、BANT 评估、调研、报价、外联序列、管道管理、再培育
- 7 个预配置 cron 例程，含每 4 小时新线索检查与周一管道周报
- CRM 四种后端可选：Google Sheets、JSON 文件、Notion、HubSpot
- 支持通过 hermes claw migrate 从 OpenClaw 的 b2b-sdr-agent-template 迁移

## 适用场景

- 让 AI 代表我 24/7 处理外贸询盘、资质筛选与跟进
- 用 Google Sheets 或 HubSpot 管理销售管道并自动生成周报
- 通过 WhatsApp 和邮件对目标市场买家发送个性化开发信

## 场景标签

 · 领域:销售自动化/B2B外贸

## 证据(README 行号)

> L5: > Autonomous AI Sales Development Representative — finds buyers, qualifies leads, sends personalized outreach, and m
> L27: hermes skills install github:iPythoning/b2b-sdr-hermes-skill
> L71: - Hermes Agent v0.7.0+

## 星数曲线

```mermaid
xychart-beta
    title "iPythoning/b2b-sdr-hermes-skill 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-18", "2026-12-23"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-24 46 → 2026-12-23 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2acbbb8a2367` · [字段定义](../../DATASET.md)*
