# nla-group/classix

⭐ 133 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nla-group/classix) · [官网](https://classix.readthedocs.io/) · 组织维护 · 中文 README

**面向数据科学家的快速可解释聚类算法 Python 库**

CLASSIX（CLustering by Aggregation with Sorting-based Indexing）是一个 Python 聚类算法库：先按第一主轴排序并将数据聚合为近邻组，再合并成簇；radius 控制组大小、minPts 控制最小簇规模，并支持 minPtsChange 复用聚合结果做二次调参。输出聚类标签的同时可生成文本与可视化解释，说明数据点为何归入同一簇。支持 DataFrame、scikit-learn pipeline 集成、Euclidean/Tanimoto/Manhattan 距离，可用 Cython 加速（无 C 编译器时自动回退、可能变慢）。面向数据分析与科研用户。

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

- 聚类结果附带文本与可视化解释（explain 方法）
- 支持 fit 后对样本外数据 predict，可集成 scikit-learn pipeline
- 支持 Euclidean、Tanimoto、Manhattan 距离与 Cython 编译加速
- minPtsChange 复用拟合结果快速调参

## 适用场景

- 对低维或高维任意形状数据做无监督聚类
- 需要向他人解释聚类划分依据的数据分析
- 检测并处理数据中的离群点/噪声簇
- 复现论文中的聚类实验结果

## 场景标签

 · 领域:机器学习/数据挖掘

## 证据(README 行号)

> L19: __CLASSIX__ is a fast, memory-efficient, and explainable clustering algorithm. Here are a few highlights:
> L21: - Ability to cluster low and high-dimensional data of arbitrary shape efficiently
> L23: - Ability to provide textual and visual explanations for the clusters

## 星数曲线

```mermaid
xychart-beta
    title "nla-group/classix 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 131 --> 134
    line [132, 133, 133]
```

2026-12-03 132 → 2027-01-02 133（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f8fa6052e957` · [字段定义](../../DATASET.md)*
