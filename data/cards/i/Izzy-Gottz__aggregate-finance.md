# Izzy-Gottz/aggregate-finance

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/Izzy-Gottz/aggregate-finance) · [官网](https://aggregate.finance) · 个人维护

**只读财务 MCP 服务器：把多家公司账目接给 AI 问答**

开源只读财务 MCP 服务器，内置复式记账账本，通过 Plaid、SimpleFIN 及直连（Mercury、Brex、Stripe、QuickBooks、Xero 等）汇集银行、卡片、支付、会计、工资与股权表数据，经一个 MCP 链接或 REST API（40 个工具）提供给 Claude、ChatGPT、Cursor 或自建 agent 查询。不提供任何转账/付款工具；每个 AI 的权限以一句话声明，带活动日志、30 天撤销与注入攻击测试。支持托管版与 Docker/Node 自托管（Postgres 或 SQLite）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 只读设计：无任何可移动资金的工具或连接
- 40 个 MCP 工具覆盖现金、发票、损益、MRR、cap table 等查询与记账
- 每个 AI 独立权限声明 + 全量日志 + 30 天 undo + KMS 加密令牌
- 托管版与自托管同代码，AGPL-3.0 开源

## 适用场景

- 创始人跨多家公司问现金、runway 与欠款
- 让 AI 查询逾期发票和应收款
- 投资者查看各公司持股估值
- 个人把银行卡账户接入私有空间供 AI 查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Aggregate is a read-only finance MCP server: an open-source double-entry ledger that connects your banks, cards, pa
> L35:  Banks, payment apps, accounting, invoices, payroll, cap table and receipts all flow into Aggregate, which serves t

## 星数曲线

```mermaid
xychart-beta
    title "Izzy-Gottz/aggregate-finance 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ab58999e472d` · [字段定义](../../DATASET.md)*
