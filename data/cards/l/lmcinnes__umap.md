# lmcinnes/umap

⭐ 8,356 · Python · BSD-3-Clause · 推送 2026-12-16 · [GitHub](https://github.com/lmcinnes/umap) · [官网](https://umap-learn.readthedocs.io) · 个人维护

**给科研与开发者的非线性降维与可视化库（UMAP）**

UMAP（Uniform Manifold Approximation and Projection）是通用非线性降维技术实现，可用于可视化及作为其他机器学习任务的预处理步骤。算法基于黎曼流形与模糊拓扑结构假设建模，通过搜索保持拓扑结构的低维投影得到嵌入。继承 sklearn 类接口，支持 fit_transform 与 transform，可嵌入 sklearn pipeline；支持有监督/半监督降维、稀疏矩阵、多种距离度量、新样本加入已有嵌入，并集成 densMAP 与 UMATO 变体。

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

- 继承 sklearn transformer 接口，可作 pipeline 预处理步骤
- 支持有监督/半监督降维与稀疏矩阵输入
- 支持余弦、相关等非度量距离及逆变换、双曲嵌入等实验特性
- 内置 densMAP 与 UMATO 算法支持

## 适用场景

- 高维数据（如 MNIST、单细胞转录组）的二维可视化
- 聚类前用 UMAP 做降维预处理并配合 hdbscan
- 词向量等需要余弦距离的嵌入可视化
- 为监督降维任务利用已有标签信息

## 场景标签

 · 领域:机器学习/数据降维与可视化

## 证据(README 行号)

> L45: Uniform Manifold Approximation and Projection (UMAP) is a dimension reduction
> L210: The umap package inherits from sklearn classes, and thus drops in neatly

## 星数曲线

```mermaid
xychart-beta
    title "lmcinnes/umap 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 8331 --> 8358
    line [8333, 8337, 8336, 8338, 8339, 8340, 8344, 8345, 8341, 8343, 8345, 8347, 8348, 8349, 8350, 8353, 8352, 8355, 8356, 8355, 8355]
```

2026-11-18 8,333 → 2026-12-17 8,355（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9fbde4c13111` · [字段定义](../../DATASET.md)*
