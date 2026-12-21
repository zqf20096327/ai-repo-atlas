# tdavidson/portfolio

⭐ 82 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/tdavidson/portfolio) · [官网](https://hemrock.com/portfolio) · 个人维护

**自托管的开源风投基金运营与 LP 报告系统**

面向风投基金的开源软件：从创始人更新提取指标生成投资组合仪表盘、覆盖从项目筛选到投资备忘录的流程、LP 信件与出资报表、以及基于复式记账的基金账务。部署在用户自有基础设施与数据库上，用户自行选择 AI provider；可通过 MCP 将 Claude 或 ChatGPT 连接到自己的部署进行查询与操作，助手提出的变更需人工批准。Apache 2.0 许可，作者提供付费部署与支持服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从转发的创始人更新中由 AI 识别公司并提取指标、投资与现金流，异常值进入审核队列
- 每个实体自动维护复式账本，报表、资本账户与 carry 从账本推导
- 通过 MCP 将 Claude/ChatGPT 连接到自有部署，无服务器 AI key 时由用户自己的助手执行 AI 工作
- 可复现的期结算 bundle 与哈希链审计记录

## 适用场景

- solo GP 用自有账本生成季度 LP 报告包
- SPV 从设立起按主体记账并通过门户对接 LP
- 把邮件转发的创始人更新转为跟踪的指标与 TVPI
- 用自己的账本逐行核对基金行政管理人的数据

## 场景标签

 · 领域:金融/风投基金运营

## 证据(README 行号)

> L18: Free, open source software for venture funds: portfolio reporting built from founder updates, the investment workfl
> L47: - **Your AI, your data** — Connect Claude or ChatGPT to your own deployment over MCP with a plugin built for your a

## 星数曲线

```mermaid
xychart-beta
    title "tdavidson/portfolio 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 74 --> 83
    line [75, 76, 77, 78, 79, 80, 81, 82, 82]
```

2026-11-22 75 → 2026-12-21 82（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `af986da1db92` · [字段定义](../../DATASET.md)*
