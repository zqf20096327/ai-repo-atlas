# mlr-org/mlr3cluster

⭐ 27 · R · LGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/mlr-org/mlr3cluster) · [官网](https://mlr3cluster.mlr-org.com/) · 组织维护

**mlr3 生态的 R 聚类分析扩展包**

mlr3 机器学习生态的聚类分析扩展包，接替 mlr2 中的聚类能力。提供 39 种聚类 learner（划分式、层次、模糊等）与 13 个聚类性能度量，内置 2 个入门聚类任务，并通过 mlr3viz 支持一行代码生成可视化。各 learner 依赖不同的后端 R 包（如 dbscan、cluster、RWeka、ClusterR 等）。安装方式为 CRAN 稳定版或 GitHub 开发版，文档见包官网与 mlr3book 聚类章节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 种聚类 learner，覆盖划分式、层次、模糊等方法
- 13 个聚类性能度量（如 Silhouette、Davies-Bouldin）
- 内置 2 个入门聚类任务
- 与 mlr3viz 集成实现一行代码可视化

## 适用场景

- 在 mlr3 框架下统一运行和评估多种聚类算法
- 用内置任务上手 R 聚类分析
- 为聚类结果计算 Silhouette 等内部度量指标

## 场景标签

 · 领域:机器学习/聚类分析

## 证据(README 行号)

> L14: **mlr3cluster** is an extension package for cluster analysis within the
> L38: - A selection of 39 clustering learners that represent a wide variety of

## 星数曲线

```mermaid
xychart-beta
    title "mlr-org/mlr3cluster 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-03 27 → 2027-01-02 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `66f55ef7966c` · [字段定义](../../DATASET.md)*
