# mlverse/cuda.ml

⭐ 53 · R · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/mlverse/cuda.ml) · [官网](https://mlverse.github.io/cuda.ml/) · 组织维护

**RAPIDS cuML 的 R 接口：GPU 加速机器学习库**

为 RAPIDS cuML 提供 R 语言接口的 CRAN 包，覆盖聚类（DBSCAN/K-Means）、降维（PCA/UMAP/TSNE/tSVD）、线性与非线性模型（回归/分类/随机森林/KNN/SVM）等算法，并可作为 tidymodels {parsnip} 引擎使用。CRAN 包本身不含编译代码，通过 cuda_ml_install() 下载预置 CUDA 13.2.2、cuML 26.06、Treelite 4.7.0 的原生后端，完整运行时约 1.6 GiB。原生操作要求 Linux x86_64（glibc 2.28+），Windows 需 WSL2；GPU 运算需 NVIDIA GPU 与 580+ 驱动，另有免 CUDA 的 CPU nvForest 推理后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供聚类、降维、线性/非线性模型等 GPU 加速算法的 R 接口
- 提供 {parsnip} 绑定，可作 tidymodels 引擎使用
- cuda_ml_install() 自动准备带 CUDA/cuML/Treelite 的原生后端
- 支持免 CUDA 的 CPU-only nvForest 推理部署路径

## 适用场景

- 在 R 中用 GPU 加速运行 K-Means、DBSCAN 等聚类分析
- 通过 tidymodels/parsnip 工作流训练 GPU 加速的监督模型
- 用 UMAP/t-SNE 将高维数据嵌入低维空间做可视化
- 在 CPU 环境部署 nvForest 随机森林推理

## 场景标签

 · 领域:机器学习/R 数据科学

## 证据(README 行号)

> L6: The goal of {cuda.ml} is to provide a simple and intuitive R interface
> L8: suite of GPU-accelerated machine learning libraries powered by
> L10: development, and currently implements R interfaces for the algorithms

## 星数曲线

```mermaid
xychart-beta
    title "mlverse/cuda.ml 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-31"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-12-01 51 → 2026-12-31 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b09f9a768cc9` · [字段定义](../../DATASET.md)*
