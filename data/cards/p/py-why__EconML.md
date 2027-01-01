# py-why/EconML

⭐ 4,907 · Jupyter Notebook · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/py-why/EconML) · [官网](https://www.microsoft.com/en-us/research/project/alice/) · 组织维护

**从观测数据估计异质性处理效应的 Python 因果推断库**

Microsoft Research ALICE 项目下的 Python 包，用于结合机器学习与计量经济学方法、从观测数据估计异质性处理效应。实现 Double Machine Learning、Causal Forests、正交随机森林、Meta-Learners、Doubly Robust Learner 及工具变量方法，多数方法提供置信区间与推断结果（p 值、z 统计量）。另含 CATE 模型的树解释器、策略解释器、SHAP 支持与离线策略学习模块，统一 API 构建，可通过 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 DML、Causal Forests、正交随机森林、Meta-Learners 等处理效应估计方法
- 支持工具变量（IV）下的 DML 与双重稳健估计
- 提供 CATE 树解释器、策略解释器与 SHAP 值可解释性
- 统一 API，兼容 sklearn 模型选择与估计器

## 适用场景

- 估计干预对具有特定特征的样本的因果效应
- 基于处理效应模型生成个性化推荐处理策略
- 对因果效应模型进行可解释性分析与统计推断

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L10: **EconML** is a Python package for estimating heterogeneous treatment effects from observational data via machine l
> L14: * Maintain flexibility in modeling the effect heterogeneity (via techniques such as random forests, boosting, lasso

## 星数曲线

```mermaid
xychart-beta
    title "py-why/EconML 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4861 --> 4911
    line [4865, 4867, 4868, 4869, 4871, 4872, 4871, 4870, 4871, 4873, 4881, 4883, 4884, 4885, 4887, 4888, 4889, 4890, 4891, 4893, 4907, 4907]
```

2026-12-02 4,865 → 2027-01-01 4,907（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `274f7011a28e` · [字段定义](../../DATASET.md)*
