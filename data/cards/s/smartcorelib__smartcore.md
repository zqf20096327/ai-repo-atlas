# smartcorelib/smartcore

⭐ 987 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/smartcorelib/smartcore) · [官网](https://smartcorelib.github.io) · 组织维护

**Rust 机器学习与数值计算库，覆盖经典监督/无监督算法**

smartcore 是面向 Rust 的机器学习库，提供线性模型、树模型与集成、SVM、KNN、朴素贝叶斯、聚类、矩阵分解、预处理与模型选择等模块，附带 CSV 读取器、数据集生成器和内置数据集。默认面向 WASM/WASI 构建，支持浏览器与嵌入式部署；通过 Cargo.toml 安装，可选 features 包括 datasets、serde、ndarray 集成与 lazy-normalization。0.7.0 起 datasets feature 不再默认启用 std_rand。提供 Jupyter Notebook 配套仓库与基准测试图表页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖线性模型、树/森林、SVM、KNN、朴素贝叶斯、聚类与矩阵分解等经典算法
- WASM/WASI-first 默认配置，支持浏览器部署（附 wasm-bindgen K-Means 示例）
- 模块化线性代数抽象与可选 ndarray 集成
- 内置 CSV 读取器、数据集生成器与基准测试趋势图

## 适用场景

- 在 Rust 项目中训练分类/回归/聚类模型
- 将机器学习编译到 WebAssembly 在浏览器中运行
- 用内置数据集与 Jupyter（EVCXR）笔记本实验 API

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L13: smartcore is a fast, ergonomic machine learning library for Rust, covering classical supervised and unsupervised me
> L17: - Broad algorithm coverage: linear models, tree-based methods, ensembles, SVMs, neighbors, clustering, decompositio
> L79: - Clustering: K-Means, DBSCAN, agglomerative (including single-linkage), with K-Means++ initialization and utilitie

## 星数曲线

```mermaid
xychart-beta
    title "smartcorelib/smartcore 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 978 --> 989
    line [980, 979, 981, 982, 983, 984, 985, 986, 988, 987, 987]
```

2026-11-19 980 → 2026-12-18 987（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9774c9e424ae` · [字段定义](../../DATASET.md)*
