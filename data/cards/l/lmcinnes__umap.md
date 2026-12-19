# lmcinnes/umap

⭐ 8,356 · Python · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/lmcinnes/umap) · [官网](https://umap-learn.readthedocs.io) · 个人维护

**给数据科研工作者的通用非线性降维与可视化 Python 库**

UMAP 是一个流形学习降维库，可用于可视化及一般非线性降维，基于黎曼流形与模糊拓扑结构假设建模，通过搜索保持拓扑结构的低维投影得到嵌入。API 继承 sklearn 类，可作为预处理 transformer 嵌入 sklearn 管线；支持监督/半监督降维、稀疏矩阵、多种距离度量（含 cosine/correlation）、transform 增量添加新点、inverse transform 等实验特性，并集成 densMAP 与 UMATO 算法。依赖 Python 3.10+、numba、pynndescent 等，经 conda-forge 或 PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 降维与可视化双重用途，继承 sklearn 类，fit_transform 一行调用
- 支持监督/半监督降维、稀疏矩阵输入与 transform 添加新点
- 多种距离度量包括 cosine 与 correlation 等非度量距离
- 包内提供 densMAP（密度保持）与 UMATO（全局结构保持）算法支持

## 适用场景

- 高维数据降到二维做可视化探索
- 作为聚类等下游 ML 任务的降维预处理步骤
- 用 cosine 距离嵌入词向量
- 处理百万级维度的稀疏数据集

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L45: Uniform Manifold Approximation and Projection (UMAP) is a dimension reduction
> L55: topological structure. The embedding is found by searching for a low dimensional
> L210: The umap package inherits from sklearn classes, and thus drops in neatly

## 星数曲线

```mermaid
xychart-beta
    title "lmcinnes/umap 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 8334 --> 8358
    line [8336, 8338, 8339, 8340, 8344, 8345, 8341, 8343, 8345, 8347, 8348, 8349, 8350, 8353, 8352, 8355, 8356, 8355, 8356, 8356]
```

2026-11-20 8,336 → 2026-12-19 8,356（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `253ed716a996` · [字段定义](../../DATASET.md)*
