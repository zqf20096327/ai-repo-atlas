# scikit-learn-contrib/imbalanced-learn

⭐ 7,151 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/scikit-learn-contrib/imbalanced-learn) · [官网](https://imbalanced-learn.org) · 组织维护

**处理类别不平衡数据集的 Python 重采样工具库**

imbalanced-learn 是一个 Python 库，为类别严重不平衡的数据集提供多种重采样技术，兼容 scikit-learn 并属于 scikit-learn-contrib 项目。README 说明其动机：多数分类算法在各类样本数量大致相同时表现最佳，通过重采样数据集来抵消不平衡。依赖 Python>=3.11、NumPy、SciPy、scikit-learn、pytest，可选支持 Pandas、TensorFlow、Keras；支持 pip/conda 安装及 GitHub 源码安装，提供开发者模式与 pre-commit 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供针对类别不平衡数据集的重采样技术集合
- 与 scikit-learn 兼容，属 scikit-learn-contrib 项目
- 支持 TensorFlow/Keras 模型的可选依赖集成
- 遵循 Scientific Python SPEC 0 最低依赖规范

## 适用场景

- 处理少数类样本远少于多数类的分类数据集
- 在 scikit-learn 流水线中加入重采样步骤
- 引用 JMLR 论文用于学术研究

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L43: imbalanced-learn is a python package offering a number of re-sampling techniques
> L44: commonly used in datasets showing strong between-class imbalance.
> L45: It is compatible with scikit-learn_ and is part of scikit-learn-contrib_

## 星数曲线

```mermaid
xychart-beta
    title "scikit-learn-contrib/imbalanced-learn 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7137 --> 7152
    line [7139, 7138, 7139, 7141, 7145, 7146, 7147, 7148, 7149, 7148, 7150, 7151, 7151]
```

2026-12-02 7,139 → 2027-01-01 7,151（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3f78ad05df65` · [字段定义](../../DATASET.md)*
