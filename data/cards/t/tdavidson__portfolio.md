# tdavidson/portfolio

⭐ 81 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/tdavidson/portfolio) · [官网](https://hemrock.com/portfolio) · 个人维护

**风投机构自托管的投资组合管理与 LP 报告系统**

面向风险投资基金的开源组合报告、投资流程与基金运营软件：从创始人更新中用 AI 抽取指标与现金流，覆盖从项目筛选、尽调备忘录到复式记账、资本账户、LP 报表与门户的完整流程。部署在用户自己的基础设施上，通过 MCP 接入用户自己的 Claude/ChatGPT 助手，无服务器 AI key 也可运行；每个数字来自真实复式账本，提供哈希链审计与可复验的期末结算包。Apache 2.0 许可，作者另提供付费部署支持服务。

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

- 创始人更新/AI 抽取指标进入组合仪表盘与报告
- 每个实体复式账本，报表由记账自动派生，支持 SHA-256 可复验 close
- MCP + REST API 双通道，助手变更需人工审批并记录审计链
- Shadow books 逐行核对基金管理人的报表

## 适用场景

- Solo GP 用自己的账本生成季度 LP 报告包
- 转发创始人邮件自动更新组合指标与 TVPI
- 核对基金管理人出具的数据后再发给 LP
- 通过 Claude/ChatGPT 对话查询和操作基金数据

## 场景标签

 · 领域:金融/基金运营软件

## 证据(README 行号)

> L18: Free, open source software for venture funds: portfolio reporting built from founder updates, the investment workfl
> L47: - **Your AI, your data** — Connect Claude or ChatGPT to your own deployment over MCP with a plugin built for your a

## 星数曲线

```mermaid
xychart-beta
    title "tdavidson/portfolio 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 74 --> 82
    line [75, 76, 77, 78, 79, 80, 81, 81]
```

2026-11-18 75 → 2026-12-17 81（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a26416cd2db4` · [字段定义](../../DATASET.md)*
