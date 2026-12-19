# xRiskLab/fastwoe

⭐ 24 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/xRiskLab/fastwoe) · 组织维护

**机器学习实践者的分类特征 WOE 编码与统计推断 Python 库**

Python 库，对分类特征做 Weight of Evidence 编码并提供基于似然比的统计推断，面向二分类与多分类问题的可解释特征工程。基于 scikit-learn TargetEncoder 实现，提供 WOE 值的标准误与置信区间、IV 显著性检验、高基数类别预处理、决策树与 FAISS KMeans 分箱、单调约束及 softmax/条件 WOE。遵循 scikit-learn transformer 接口；README 提示 predict 概率输出依赖特征独立的朴素假设。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WOE 编码附带标准误与置信区间，IV 提供显著性检验
- 支持多分类（one-vs-rest）、条件 WOE 与 JointWoe
- 内置决策树分箱、FAISS KMeans 分箱与单调约束
- 遵循 scikit-learn transformer 接口，可在 Pyodide/JupyterLite 中运行

## 适用场景

- 信用评分模型中的可解释特征编码
- 对分类特征做 IV 分析与显著性筛选
- 为逻辑回归生成带置信区间的 WOE 特征

## 场景标签

 · 领域:机器学习/统计计算

## 证据(README 行号)

> L11: FastWoe is a Python library for efficient **Weight of Evidence (WOE)** encoding of categorical features and statist
> L28: - **Compatible with scikit-learn**: Follows scikit-learn's preprocessing transformer interface

## 星数曲线

```mermaid
xychart-beta
    title "xRiskLab/fastwoe 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-20 24 → 2026-12-19 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `98a50ec88b4f` · [字段定义](../../DATASET.md)*
