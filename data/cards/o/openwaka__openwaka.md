# openwaka/openwaka

⭐ 306 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/openwaka/openwaka) · [官网](https://go.openwaka.com/github) · 组织维护 · 中文 README

**团队级 AI 员工：在 Slack/WhatsApp/Telegram 接任务并交付结果**

自托管的开源 AI 员工应用：团队共享一个 Waka 实例，成员通过 Web 聊天、Slack、WhatsApp、Telegram 或 iMessage 下达任务，Waka 读取团队文件与 Doc、运行沙箱脚本、调用 1,700+ 应用集成（经 OpenConnector）与 6,000+ 外部数据 API，并可在计划任务中定时交付报告。默认对外发消息、付款、删除等操作需成员在聊天内批准。模型经 Vercel AI Gateway 配置，默认 Claude Sonnet 5.6。生产部署仅支持 Vercel，本机可 Docker Compose 全栈运行；自托管需 OOMOL 与 AIsa 的 API key。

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

- Web/Slack/WhatsApp/Telegram/iMessage 多渠道收发任务与结果
- 1,700+ 应用集成（OpenConnector）与 6,000+ 外部数据 API
- 审批机制：对外消息、付款、删除等默认等待成员批准
- 技能与 Doc 团队共享，含团队/个人/频道记忆与定时自动化

## 适用场景

- 每周一自动汇总 Stripe 支付与 Google Ads 支出并回传 Slack
- 让 AI 核对 Zendesk 工单与 Shopify 订单并起草退款回复
- 把已签提案转成带负责人与期限的交付计划 Doc
- 对两名竞品做市场调研并输出带引用的 PDF

## 场景标签

`AI 助手` `聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Hi, I’m Waka, your team’s AI employee. Hire me where your team works and connect your apps.
> L99: - **Models** — Any model on Vercel AI Gateway, set with `WAKA_MODEL`. The default is Claude Sonnet 5.6. Optionally 
> L137: |Run the open source version for my team|**Deploy on Vercel** for a production URL and control over your code, sto

## 星数曲线

```mermaid
xychart-beta
    title "openwaka/openwaka 星数(近 13 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 55 --> 328
    line [77, 144, 235, 258, 266, 271, 282, 289, 292, 294, 298, 301, 306]
```

2026-12-16 77 → 2026-12-30 306（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `03329813ef92` · [字段定义](../../DATASET.md)*
