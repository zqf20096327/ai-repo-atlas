# posit-dev/pointblank

⭐ 595 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/posit-dev/pointblank) · [官网](https://posit-dev.github.io/pointblank/) · 组织维护

**给数据团队用的数据质量校验与监控工具包**

Python 数据校验库：以校验计划描述数据应满足的规则，对 Polars/Pandas DataFrame、数据库表（DuckDB、PostgreSQL、Snowflake、BigQuery 等）和 PySpark 执行检查，输出可分享的报告，并支持失败行抽取、通过/失败行拆分、阈值分级（warning/error/critical）与超阈动作（如 Slack 通知）。另提供 YAML 工作流、CLI（可接入 CI/CD 的退出码）、LLM 起草校验计划、MCP server、合成测试数据生成，以及面向模型训练数据的检查（数据泄漏、分布漂移、消融实验）。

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

- 同一校验计划覆盖 Polars/Pandas/PySpark 与多种数据库后端
- 阈值分级与超阈动作（如 Slack 消息）
- LLM 起草校验计划与 AI 校验编辑器（可选 extra `generate`）
- check_splits/check_synthetic 检查训练数据泄漏与分布漂移

## 适用场景

- 在 CI/CD 流水线中运行数据质量检查
- 为数据管道设置阈值告警与可分享的校验报告
- 训练模型前检查数据集的重复、泄漏与标签分布
- 从 schema 生成可复现的合成测试数据

## 场景标签

 · 领域:数据工程/数据质量

## 证据(README 行号)

> L93: Pointblank is a data validation library for Python. You describe what your data should look like in a validation pl
> L144: Other extras add optional features, such as `generate` (for drafting plans with an LLM), `mcp` (the MCP server), a
> L181: If you're not sure where to start with a table, `DraftValidation` can have an LLM draft a plan for you. It sends t

## 星数曲线

```mermaid
xychart-beta
    title "posit-dev/pointblank 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 501 --> 603
    line [509, 566, 586, 595]
```

2026-12-13 509 → 2026-12-18 595（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eebb8a6b88b4` · [字段定义](../../DATASET.md)*
