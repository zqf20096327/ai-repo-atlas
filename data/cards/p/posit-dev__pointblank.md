# posit-dev/pointblank

⭐ 597 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/posit-dev/pointblank) · [官网](https://posit-dev.github.io/pointblank/) · 组织维护 · 中文 README

**给数据团队的多后端数据质量校验与报告库**

Pointblank 是 Python 数据校验库：用户以验证步骤计划声明数据应满足的条件，库对每个值执行检查并输出可读报告，供编写检查者、数据负责人与使用者共同查看。同一计划可运行于 Polars、Pandas、PySpark 及 DuckDB、PostgreSQL、Snowflake、BigQuery 等数据库表。提供阈值与告警、YAML 与 pb 命令行（含 CI 退出码）、表对比、训练数据检查、合成测试数据生成，以及 LLM 起草/修改验证计划的附加功能。需 Python 3.10+ 及至少一个 DataFrame 后端。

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

- 68 个验证方法，支持多列、分组与转换后检查
- 同一计划跨 Polars/Pandas/PySpark 与多种数据库运行
- YAML 工作流与 pb 命令行，退出码可接入 CI
- 报告支持 40 种语言，含质量评分与数据卡

## 适用场景

- 为数据管道设置质量阈值、告警与 CI 校验
- 管道重构或表迁移后对比两表差异
- 检查模型训练数据的泄漏、分布与文本质量
- 从 schema 生成含真实感字段的测试数据

## 场景标签

 · 领域:数据工程/数据质量

## 证据(README 行号)

> L31: **Pointblank** is a data validation library for Python. You write down what your data should look like as a plan of
> L253: ## Validation with an LLM
> L120: Other extras turn on features: `generate` (plans drafted by an LLM), `mcp` (the MCP server), `otel` (OpenTelemetry

## 星数曲线

```mermaid
xychart-beta
    title "posit-dev/pointblank 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 501 --> 605
    line [509, 566, 586, 595, 596, 597]
```

2026-12-13 509 → 2026-12-20 597（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `682b198e0707` · [字段定义](../../DATASET.md)*
