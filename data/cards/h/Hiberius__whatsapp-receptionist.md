# Hiberius/whatsapp-receptionist

⭐ 41 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Hiberius/whatsapp-receptionist) · [官网](https://generationl.agency/?utm_source=github&utm_campaign=whatsapp-receptionist) · 组织维护

**给预约型商户的 WhatsApp AI 前台：自动应答、订预约、必要时转人工**

自托管的 WhatsApp AI 接待员应用：基于固定规则前置过滤（紧急/STOP/求人工），Haiku 分类意图，预约由代码查空闲时段写入数据库（拒双订），问题类消息由 Opus 结合商户价格、营业时间与备注生成回复；支持语音笔记转写（ElevenLabs）、Google Calendar、多商户隔离与 Stripe 月费。语言为英语与意大利语。技术栈 Next.js 15/React 19/Node 22/Supabase PostgreSQL，MIT 许可，可部署在 Vercel 或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定规则先行拦截紧急与人工请求，AI 之前检查告警信号
- 预约时段由代码与数据库决定，模型不做空档判定
- 多商户单实例隔离，各自号码、设置与对话
- 无 Claude key 时以固定规则回复，可脱离 AI 运行

## 适用场景

- 牙科诊所/美容沙龙用 WhatsApp 自动应答并订预约
- 代理机构为客户各自号码托管接待服务
- 夜间营业外时段自动回复价格与空档咨询

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  The open-source AI receptionist for WhatsApp
> L149:  A WhatsApp message meets the fixed rules first: an emergency goes straight to a person. Then Claude Haiku 5.5 wor
> L151: 1. **Fixed rules read the message first.** Emergencies, legal threats, STOP and requests for a person are caught h

## 星数曲线

```mermaid
xychart-beta
    title "Hiberius/whatsapp-receptionist 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-25"]
    y-axis "stars" 34 --> 42
    line [35, 36, 37, 38, 39, 40, 41, 41]
```

2026-11-26 35 → 2026-12-25 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `663251f583fc` · [字段定义](../../DATASET.md)*
