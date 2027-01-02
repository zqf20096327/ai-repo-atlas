# alitrack/duckdb-ml

⭐ 14 · Rust · 推送 2026-12-31 · [GitHub](https://github.com/alitrack/duckdb-ml) · 个人维护

**DuckDB 扩展：用 SQL/Rust 做机器学习与生存分析**

duckdb-ml 是 DuckDB 扩展，提供列式原生的训练+推理机器学习能力，用纯 Rust 实现，无 Python 依赖。覆盖 35 个算法（回归、SVM、树模型、GLM、生存分析 Cox/Kaplan-Meier、聚类、降维、GBDT、神经网络、KNN、朴素贝叶斯、ARIMA 等），并支持 Mendelian Randomization、配对模型比较（DeLong/McNemar）、二分类概率评估、可移植多分类模型、SHAP/置换重要性等模型解释功能。面向需要在 SQL 环境内完成建模与统计推断的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现的 35 个算法，无 Python 依赖
- 生存分析：Cox 比例风险与 Kaplan-Meier
- 配对模型比较：DeLong 检验、McNemar、Holm/Bonferroni/BH 多重校正
- 模型解释：置换重要性、部分依赖、SHAP 值

## 适用场景

- 在 DuckDB 内用 SQL 训练和推理机器学习模型
- 医学/流行病学中做 Cox 回归与 Kaplan-Meier 生存分析
- 比较多个模型的 ROC/PR 曲线并做统计检验
- 对已保存模型计算 SHAP 归因与特征重要性

## 场景标签

 · 领域:数据科学/统计分析工具

## 证据(README 行号)

> L3: **Lightweight, columnar-native, train+inference ML extension for DuckDB.**
> L13: ## Algorithms (35)

## 星数曲线

```mermaid
xychart-beta
    title "alitrack/duckdb-ml 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2027-01-01 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `70dc56ecdf8b` · [字段定义](../../DATASET.md)*
