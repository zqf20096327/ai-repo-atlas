# smartcorelib/smartcore

⭐ 989 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/smartcorelib/smartcore) · [官网](https://smartcorelib.github.io) · 组织维护

**Rust 机器学习与数值计算库：监督/无监督算法与线性代数**

smartcore 是面向 Rust 的机器学习库，覆盖经典监督与无监督方法：线性模型、树与集成、SVM、KNN、聚类、矩阵分解、预处理、模型选择与评估指标。采用模块化线性代数抽象，可选 ndarray 绑定；默认以 WASM/WASI 优先配置以支持浏览器与嵌入式部署，serde 与内置数据集为可选特性。通过 Cargo.toml 添加依赖安装，配套 Jupyter Notebook 仓库用于上手，并在 GitHub Pages 发布基准趋势图表。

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

- 覆盖线性模型、树/集成、SVM、KNN、朴素贝叶斯、聚类、矩阵分解等算法模块
- 可选 ndarray 绑定与 lazy-normalization 特性
- WASM/WASI-first 默认配置，含 wasm-bindgen K-Means 示例
- 内置 CSV 读取器、数据集生成器与特征门控的样例数据集

## 适用场景

- 在 Rust 项目中训练 KNN、随机森林、SVM 等模型做分类回归
- 编译到 WebAssembly 在浏览器中运行聚类/预测
- 离线环境下的经典机器学习实验与教学（Notebook）

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L13: smartcore is a fast, ergonomic machine learning library for Rust, covering classical supervised and unsupervised me
> L17: - Broad algorithm coverage: linear models, tree-based methods, ensembles, SVMs, neighbors, clustering, decompositio
> L93: - Clustering: K-Means, DBSCAN, agglomerative (including single-linkage), with K-Means++ initialization and utilitie

## 星数曲线

```mermaid
xychart-beta
    title "smartcorelib/smartcore 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-27", "2026-12-31"]
    y-axis "stars" 981 --> 990
    line [982, 983, 984, 985, 986, 988, 987, 988, 989]
```

2026-12-01 982 → 2026-12-31 989（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0d9692187117` · [字段定义](../../DATASET.md)*
