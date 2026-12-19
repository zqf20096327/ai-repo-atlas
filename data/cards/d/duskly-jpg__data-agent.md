# duskly-jpg/data-agent

⭐ 103 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/duskly-jpg/data-agent) · 个人维护 · 中文 README

**自然语言问数 DataAgent：自动出 SQL 与结论并治理幻觉**

以 Python 运行的业务问数 Demo：自然语言问题经语义层（metrics.py 定义 10 个指标口径）映射为参数化 SQL，只查 ADS 视图，输出结论；核心机制是四道闸（含 SQLite set_authorizer 只读控制、量级校验）与三裁判 fail-closed（意图重解析、口径片段检查、主数值对账），13 条负样本全部拦截并留痕。本地零凭证可跑，可部署到 Cloudflare D1 + Workers AI + R2；仅支持结构化业务问题，开放归因问题拒答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语义层 metrics.py 作为 10 个指标口径唯一真源，只注入命中指标的 schema 片段
- 四道闸 + 三裁判 fail-closed，13 条负样本全拒并逐条审计留痕
- Gate2 用 SQLite set_authorizer 在数据库内核层拒绝写操作与危险语句
- agent/compose.py 对排行/对比/趋势类非预设问题动态生成 SQL，口径不漂移

## 适用场景

- 业务人员用自然语言查询留存、GMV、转化率等指标并拿到带口径的结论
- 在 nl2sql 系统中落地防 SQL 臆造与越权的准入校验
- 教学演示 ODS→DWD→DWS→ADS 数仓分层与指标口径管理

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L4: > **自然语言问「上周华东新客 7 日留存」→ 自动出 SQL 和结论**，中间用四道闸 + 三裁判把大模型幻觉治理做实。
> L14: |大模型幻觉治理|四道闸 + 三裁判 fail-closed + 13 条负样本全拒 + 逐条审计留痕|

## 星数曲线

```mermaid
xychart-beta
    title "duskly-jpg/data-agent 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 15 --> 111
    line [23, 44, 55, 71, 78, 84, 92, 98, 103]
```

2026-12-10 23 → 2026-12-19 103（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d898d71fa6ea` · [字段定义](../../DATASET.md)*
