# openwaka/openwaka

⭐ 298 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/openwaka/openwaka) · [官网](https://go.openwaka.com/github) · 组织维护

**开源 AI 员工应用：团队在 Slack 等渠道雇佣并协作**

面向团队的 AI 员工（AI employee）应用，定位为 Viktor 的开源替代：成员通过 Web 聊天、Slack、WhatsApp、Telegram 或 iMessage 分配任务，结果回传同一会话。关键机制包括团队级 Skills/Docs/记忆共享、发消息/删数据等操作需成员在聊天内审批、定时自动化与 webhook 触发、沙箱内运行脚本生成文件。集成经 OpenConnector（需 OOMOL API key）达 1,700+ 应用，另提供 6,000+ 外部数据 API（需 AISA_API_KEY）。托管多团队需商业许可。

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

- Web/Slack/WhatsApp/Telegram/iMessage 多渠道收发任务
- 审批机制：发送、删除、付款、循环任务须成员在聊天内确认
- 1,700+ 应用集成（OpenConnector）与 6,000+ 外部数据 API
- 定时自动化、webhook 触发与沙箱脚本运行

## 适用场景

- 每周一在 Slack 自动生成收入与支出对比报表
- 客服团队核对订单、退货政策与历史对话后起草回复
- 销售团队用外部数据筛选并排序优先跟进的线索
- 把已签署提案转成带负责人和期限的交付计划

## 场景标签

`AI 助手` `工作流自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L3: Hi, I’m Waka, your team’s AI employee. Hire me where your team works and connect your apps.
> L40: Mention Waka in a Slack thread or send a direct message on WhatsApp, Telegram or iMessage. Waka brings the result b
> L96: - **Approvals** — Outgoing and destructive connector actions, MCP tools that are not read-only, paid lookups over t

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `946da2170c04` · [字段定义](../../DATASET.md)*
