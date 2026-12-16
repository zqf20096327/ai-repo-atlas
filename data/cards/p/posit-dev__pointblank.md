# posit-dev/pointblank

⭐ 566 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/posit-dev/pointblank) · [官网](https://posit-dev.github.io/pointblank/) · 组织维护

**Python 数据质量校验库：定义校验计划并生成可分享报告**

Pointblank 是面向 Python 的数据校验库：用户以校验计划描述数据应满足的条件，库对数据执行检查并输出可读、可分享的报告。同一套计划可运行于 Polars/Pandas DataFrame、多种数据库表（DuckDB、PostgreSQL、Snowflake、BigQuery 等）及 PySpark。支持阈值分级与动作触发、YAML 配置、CLI 与 CI/CD 集成退出码、合成测试数据生成，以及检查模型训练数据（划分泄漏、分布漂移、消融实验）。提供 LLM 起草校验计划的可选功能（`generate` extra）。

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

- 一套校验计划跨 Polars、Pandas、PySpark 与多种数据库后端
- 阈值分级（warning/error/critical）与超限动作（如 Slack 通知）
- YAML 配置与 CLI `pb`，退出码可用于 CI/CD 自动化
- check_splits/Ablation 检查训练数据划分泄漏与分布漂移

## 适用场景

- 在数据管道与 CI 中定时执行数据质量检查
- 生成符合 schema 的合成测试数据用于开发与测试
- 训练模型前检查数据泄漏、标签缺失与分布漂移
- 用 YAML 在团队间共享可版本化的校验逻辑

## 场景标签

 · 领域:数据工程/数据质量

## 证据(README 行号)

> L93: Pointblank is a data validation library for Python. You describe what your data should look like in a validation pl
> L181: If you're not sure where to start with a table, `DraftValidation` can have an LLM draft a plan for you. It sends t
> L144: Other extras add optional features, such as `generate` (for drafting plans with an LLM), `mcp` (the MCP server), a

## 星数曲线

```mermaid
xychart-beta
    title "posit-dev/pointblank 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 504 --> 571
    line [509, 566]
```

2026-12-13 509 → 2026-12-16 566（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2f5103e1a317` · [字段定义](../../DATASET.md)*
