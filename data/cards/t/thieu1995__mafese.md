# thieu1995/mafese

⭐ 96 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/thieu1995/mafese) · [官网](https://mafese.readthedocs.io) · 个人维护

**面向机器学习用户的元启发式特征选择 Python 库**

MAFESE 是一个专注特征选择（FS）问题的开源 Python 库，使用元启发式算法实现筛选法、包装法、嵌入法及无监督方法，支持分类与回归任务。提供 >200 种基于元启发式的包装方法、ANOVA/互信息/Relief 等筛选方法、Lasso 与树类嵌入方法、方差/VIF/GSR-FS 等无监督方法，内置 54 个数据集与 61 种以上性能指标。通过 pip 安装，依赖 numpy/scipy/scikit-learn/pandas/mealpy 等，支持 Python 3.8+，采用 GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- >200 种基于元启发式算法的 Wrapper 特征选择方法
- Filter/Embedded/Unsupervised 多类方法与 54 个内置数据集
- ≥61 种性能指标与目标函数，支持分类与回归
- MhaSelector 支持 seed 复现与 MultiMhaSelector 并行试验

## 适用场景

- 为分类/回归模型自动选择最优特征子集
- 在无标签数据上做无监督特征选择
- 用元启发式算法对比多种特征选择策略的效果

## 场景标签

 · 领域:机器学习/特征选择

## 证据(README 行号)

> L17: **MAFESE (Metaheuristic Algorithms for FEature SElection)** is the **largest open-source Python library** dedicated
> L18: the feature selection (FS) problem using metaheuristic algorithms. It contains filter, wrapper, embedded, and unsup

## 星数曲线

```mermaid
xychart-beta
    title "thieu1995/mafese 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 95 --> 97
    line [96, 96]
```

2026-12-28 96 → 2027-01-01 96（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6b8aa344195e` · [字段定义](../../DATASET.md)*
