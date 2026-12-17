# posit-dev/pointblank

⭐ 586 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/posit-dev/pointblank) · [官网](https://posit-dev.github.io/pointblank/) · 组织维护 · 中文 README

**给数据团队用的数据质量校验与监控工具库**

Python 数据校验库：用户以校验计划描述数据应满足的规则，库对数据执行检查并输出可分享的报告，支持提取失败行、按结果切分表、超过阈值触发动作（如 Slack 消息）。同一计划可运行于 Polars/Pandas DataFrame、多种数据库表（DuckDB、PostgreSQL、Snowflake、BigQuery 等）及 PySpark。提供 YAML 配置、CLI（pb 命令，带退出码适配 CI/CD）、40 种语言报告、合成测试数据生成，以及用 LLM 起草校验计划的 DraftValidation 和 AI 校验编辑器。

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

- 同一校验计划覆盖 Polars、Pandas、PySpark 与多种数据库后端
- YAML 配置与 CLI（pb）支持退出码，可直接嵌入 CI/CD 流水线
- DraftValidation 发送表格摘要（列类型、统计、少量值）让 LLM 起草校验计划
- 针对模型训练数据的专项检查：训练集泄漏、标签分布漂移（PSI）、数据消融实验

## 适用场景

- 在数据管道与 CI/CD 中运行可版本化的数据质量校验
- 团队共享可读的校验报告讨论数据质量问题
- 为无生产数据的场景生成按 schema 约束的合成测试数据
- 模型训练前检查数据泄漏与训练/测试集分布漂移

## 场景标签

 · 领域:数据工程/数据质量

## 证据(README 行号)

> L93: Pointblank is a data validation library for Python. You describe what your data should look like in a validation pl
> L181: If you're not sure where to start with a table, `DraftValidation` can have an LLM draft a plan for you. It sends t
> L297: A model learns from everything in its training data, including the boilerplate, the duplicates, and any rows of th

## 星数曲线

```mermaid
xychart-beta
    title "posit-dev/pointblank 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 502 --> 593
    line [509, 566, 586]
```

2026-12-13 509 → 2026-12-17 586（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `baf6b7503080` · [字段定义](../../DATASET.md)*
