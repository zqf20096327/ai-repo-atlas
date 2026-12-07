# smartcorelib/smartcore

⭐ 985 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/smartcorelib/smartcore) · [官网](https://smartcorelib.github.io) · 组织维护

**Rust 机器学习与数值计算库：监督/无监督算法开箱即用**

Rust 编写的机器学习库，覆盖经典监督与无监督方法：线性模型、决策树与随机森林/Extra Trees、SVM、KNN、朴素贝叶斯、聚类、矩阵分解与预处理，附模型选择、评估指标、CSV 读取与内置数据集。提供模块化线性代数抽象与可选 ndarray 绑定，默认面向 WASM/WASI 构建以支持浏览器与嵌入式部署。通过 Cargo.toml 引入，0.7.0 存在破坏性变更（如 datasets 特性不再启用 std_rand）。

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

- 算法覆盖线性模型、树/森林、SVM、KNN、朴素贝叶斯、聚类与矩阵分解
- WASM/WASI-first 默认，提供 wasm-bindgen 训练 K-Means 的浏览器示例
- 可选 lazy-normalization 特性降低 Lasso/ElasticNet 内存占用
- 内置 CSV 读取器、数据集生成器与 digits/diabetes 等内置数据集

## 适用场景

- 在 Rust 项目中做分类、回归或聚类建模
- 编译为 WebAssembly 在浏览器中运行机器学习模型
- 通过配套 Jupyter 笔记本环境交互式学习该库 API

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L7:  Machine Learning in Rust
> L13: smartcore is a fast, ergonomic machine learning library for Rust, covering classical supervised and unsupervised me
> L77: smartcore organizes algorithms into clear modules with consistent traits:

## 星数曲线

```mermaid
xychart-beta
    title "smartcorelib/smartcore 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-20", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 968 --> 986
    line [969, 976, 977, 978, 980, 979, 981, 982, 983, 984, 985]
```

2026-11-07 969 → 2026-12-07 985（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2a2d7b449976` · [字段定义](../../DATASET.md)*
