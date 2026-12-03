# tdavidson/portfolio

⭐ 78 · TypeScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/tdavidson/portfolio) · [官网](https://hemrock.com/portfolio) · 个人维护

**为小型风投基金提供自托管的投资组合监控与基金运营平台**

面向 solo GP、微型 VC、SPV 等小型基金的运营平台，覆盖投资组合监控、投资工作流、LP 报告与复式记账的基金会计。基于 Next.js 与 Supabase 构建，部署在用户自己的基础设施上；AI 用于从创始人更新、LP 信函中提取指标与现金流，经 MCP 接入 Claude/ChatGPT，无服务器 AI key 时由用户自己的助手完成 AI 工作。Apache 2.0 许可，作者另提供付费部署与支持服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 从创始人更新提取指标、投资与现金流，不确定结果进入复核队列
- 通过 MCP 将 Claude/ChatGPT 接入自己的部署，支持无服务器 AI key 模式
- 每个实体的复式账本自动记账，资本账户、报表、carry 与 LP 报告由账本生成
- MCP 与 REST API 为一等入口，所有变更统一走访问规则并记录审计轨迹

## 适用场景

- solo GP 用一套系统管理投资组合监控与 LP 季度报告
- 将创始人更新邮件转发给系统自动提取指标填充仪表盘
- 通过 Claude/ChatGPT 以对话方式录入投资、过账结账和查询基金数据
- 小型基金在没有专职会计的情况下维护复式账本与资本账户

## 场景标签

 · 领域:金融/投资管理

## 证据(README 行号)

> L5: Free, open source software for small venture funds: portfolio monitoring built from founder updates, LP letters and 
> L7: Portfolio is an open-source operating platform for small and emerging venture funds, from solo GPs and SPVs to micro
> L29: - **Your AI, your data** — Connect Claude or ChatGPT to your own deployment over MCP with a plugin built for your a

## 星数曲线

```mermaid
xychart-beta
    title "tdavidson/portfolio 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03"]
    y-axis "stars" 72 --> 79
    line [73, 74, 73, 74, 75, 76, 77, 78, 78]
```

2026-10-31 73 → 2026-12-03 78（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7e4efdd0cda0` · [字段定义](../../DATASET.md)*
