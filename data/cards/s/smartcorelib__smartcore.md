# smartcorelib/smartcore

⭐ 987 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/smartcorelib/smartcore) · [官网](https://smartcorelib.github.io) · 组织维护

**Rust 机器学习与数值计算库，覆盖经典监督/无监督算法**

smartcore 是 Rust 语言下的机器学习库，提供线性模型、树模型与随机森林、SVM、KNN、朴素贝叶斯、聚类、矩阵分解、预处理与模型选择评估等模块，内置示例数据集与 CSV 读取器。默认针对 WASM/WASI 目标以支持浏览器与嵌入式部署，serde 与 datasets 为可选特性；通过 Cargo.toml 引入，0.7.0 存在数据集生成器种子行为等破坏性变更，另提供 Jupyter notebook 伴随仓库与基准趋势页面。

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

- 覆盖线性模型、树/森林、SVM、KNN、朴素贝叶斯、聚类、矩阵分解等经典算法
- WASM/WASI-first 默认配置，支持浏览器与嵌入式部署（含 wasm-bindgen 的 K-Means 示例）
- 内置 digits/diabetes/breast cancer/boston 数据集与 make_blobs 等生成器（特性门控）
- CSV 矩阵读取器与 K 折、参数搜索等模型选择工具

## 适用场景

- 在 Rust 项目中做分类、回归与聚类建模
- 将 K-Means 等模型编译到 WebAssembly 在浏览器中运行
- 用内置数据集与 notebook 快速实验 Rust ML API

## 场景标签

 · 领域:机器学习/科学计算库

## 证据(README 行号)

> L13: smartcore is a fast, ergonomic machine learning library for Rust, covering classical supervised and unsupervised me
> L17: - Broad algorithm coverage: linear models, tree-based methods, ensembles, SVMs, neighbors, clustering, decompositio
> L122: smartcore adopts a WASM/WASI-first posture in defaults to ease browser and embedded deployments. Some file-system 

## 星数曲线

```mermaid
xychart-beta
    title "smartcorelib/smartcore 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 978 --> 989
    line [980, 979, 981, 982, 983, 984, 985, 986, 988, 987, 987]
```

2026-11-18 980 → 2026-12-17 987（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9ab22fc997e9` · [字段定义](../../DATASET.md)*
