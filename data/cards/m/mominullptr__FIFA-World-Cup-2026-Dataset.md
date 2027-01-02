# mominullptr/FIFA-World-Cup-2026-Dataset

⭐ 77 · Python · CC0-1.0 · 推送 2026-12-17 · [GitHub](https://github.com/mominullptr/FIFA-World-Cup-2026-Dataset) · [官网](https://mominullptr.github.io/FIFA-World-Cup-2026-Dataset/) · 个人维护

**2026 世界杯全量关系型数据集：供分析与建模使用**

覆盖 2026 年世界杯全部 104 场比赛的关系型数据集：包含 48 队 1,248 名球员、逐分钟比赛事件、官方 FIFA PMSR 预期进球、VAR 审查与 60 列无泄漏 ML 特征矩阵。数据以 SQLite、Parquet、CSV、通用主表四种格式分发，主键/外键经 13 阶段程序化校验。README 要求使用者引用其 Research Square 数据描述论文，许可为 CC0-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3NF 关系模型，含主/外键完整性校验（PRAGMA foreign_key_check = 0）
- 多格式分发：SQLite / Parquet / CSV / 通用主表
- 60 列赛前特征矩阵与比赛结果标签，按时间切分防目标泄漏
- 附 Logistic Regression、Random Forest、XGBoost 基线基准结果

## 适用场景

- 做足球比赛结果预测的机器学习建模
- 用 SQL 对赛事、球员、事件数据做关系查询分析
- 体育数据科学教学与论文研究的数据来源
- 对预期进球（xG）与实际进球做校准分析

## 场景标签

 · 领域:体育/数据集

## 证据(README 行号)

> L48: **The most complete and actively maintained FIFA World Cup 2026 relational benchmark.** A clean, authentic, 3NF-nor
> L86: - **Multi-Format Delivery**: Distributed simultaneously as a normalized SQLite database (`data/sqlite/sqlite_fifa_w
> L112: Skip tedious feature engineering. This repository provides pre-engineered machine learning matrices in `data/ml/`:

## 星数曲线

```mermaid
xychart-beta
    title "mominullptr/FIFA-World-Cup-2026-Dataset 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 77]
```

2026-12-04 75 → 2027-01-02 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c83a5f193ad5` · [字段定义](../../DATASET.md)*
