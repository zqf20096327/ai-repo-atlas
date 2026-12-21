# posit-dev/pointblank

⭐ 597 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/posit-dev/pointblank) · [官网](https://posit-dev.github.io/pointblank/) · 组织维护

**给数据团队做数据质量校验、报告与流水线监控的 Python 库**

Python 数据校验库：以校验步骤计划的形式描述数据应满足的规则，逐值检查并生成可读报告。同一计划可运行在 Polars、Pandas、PySpark 及 DuckDB、PostgreSQL、Snowflake、BigQuery 等数据库表中（检查在库内执行）。提供阈值与告警、YAML 与 pb 命令行、表对比与对账、数据契约、100 国测试数据生成、训练数据检查，以及由 LLM 起草校验计划的附加功能。需 Python 3.10+ 及一个 DataFrame 库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 71 个校验方法，覆盖比较、模式、缺失、聚合、离群、地理等类别
- 同一计划运行于多种 DataFrame 库与数据库（经 Narwhals 与 Ibis）
- YAML 计划与 pb CLI，可在 CI 中以退出码使构建失败
- LLM 起草/修改校验计划、prompt 逐行校验与 MCP server（可选 extras）

## 适用场景

- 在数据流水线和 CI 中校验数据质量并按阈值告警
- 管道重构或表迁移后对比两张表的差异行
- 为机器学习训练数据检查重复、泄漏与文本质量
- 没有生产数据时按 schema 生成合成测试数据

## 场景标签

 · 领域:数据工程/数据质量

## 证据(README 行号)

> L31: **Pointblank** is a data validation library for Python. You write down what your data should look like as a plan of
> L120: Other extras turn on features: `generate` (plans drafted by an LLM), `mcp` (the MCP server), `otel` (OpenTelemetry
> L253: ## Validation with an LLM

## 星数曲线

```mermaid
xychart-beta
    title "posit-dev/pointblank 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 501 --> 605
    line [509, 566, 586, 595, 596, 597, 597]
```

2026-12-13 509 → 2026-12-21 597（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `028d6154c9ce` · [字段定义](../../DATASET.md)*
