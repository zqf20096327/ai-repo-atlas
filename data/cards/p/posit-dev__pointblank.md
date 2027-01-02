# posit-dev/pointblank

⭐ 606 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/posit-dev/pointblank) · [官网](https://posit-dev.github.io/pointblank/) · 组织维护

**面向数据团队的多后端数据质量校验与监控 Python 库**

Python 数据校验库：用户以校验步骤计划的形式声明数据应满足的条件，库逐值检查并输出可读报告。同一计划可运行于 Polars、Pandas、PySpark 及 DuckDB、PostgreSQL、Snowflake、BigQuery 等数据库表（检查在数据库内执行）。提供阈值与告警、YAML 与 CLI（pb 命令，可接入 CI）、表对比与数据对账、质量评分、40 语言报告、100 国合成测试数据生成，以及 LLM 起草校验计划、MCP 服务器等 AI 辅助功能（部分为 extras 可选项）。需 Python 3.10+ 和至少一个 DataFrame 库。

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

- 76 个校验方法，覆盖比较、模式、聚合、缺失、异常值、地理空间与训练数据文本质量检查
- 同一校验计划跨 Polars/Pandas/PySpark 与多种数据库运行，检查在数据所在地执行
- YAML 工作流与 pb CLI，支持 CI 中以退出码控制构建成败
- LLM 起草/编辑校验计划、prompt 语义校验、MCP 服务器（需 extras 安装）

## 适用场景

- 为数据管道写入数据契约并在 CI 中拦截不合格数据
- 管道重构或表迁移后对比两张表找出缺失、多余与变更行
- 检查模型训练数据的重复、泄漏与划分不一致
- 无生产数据时按 schema 生成 100 国的可复现测试数据

## 场景标签

 · 领域:数据工程/数据质量

## 证据(README 行号)

> L31: **Pointblank** is a data validation library for Python. You write down what your data should look like as a plan of
> L120: Other extras turn on features: `generate` (plans drafted by an LLM), `mcp` (the MCP server), `otel` (OpenTelemetry
> L253: ## Validation with an LLM

## 星数曲线

```mermaid
xychart-beta
    title "posit-dev/pointblank 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 500 --> 615
    line [509, 566, 586, 595, 596, 597, 598, 603, 604, 606, 606]
```

2026-12-13 509 → 2027-01-02 606（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `20e0c03377a2` · [字段定义](../../DATASET.md)*
