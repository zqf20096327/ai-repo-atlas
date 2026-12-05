# SomeB1oody/RustyML

⭐ 349 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/SomeB1oody/RustyML) · 个人维护 · 中文 README

**纯 Rust 机器学习与深度学习库，面向 ML 开发者**

RustyML 是以纯 Rust 编写的机器学习与深度学习库，提供数据预处理、监督/无监督学习、异常检测、序列网络与图网络模型，以及回归、分类、聚类的评估指标。基于 ndarray 数组实现，部分核心计算通过 Rayon 并行并支持串行/并行路径的工作阈值控制；支持随机种子流、模型经 Serde/postcard 保存加载及网络检查点。通过 feature flags 按模块编译，1.0.0 前 API 可能随小版本变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖监督/无监督学习、异常检测、序列网络与图网络模型
- Rayon 并行内核与串行/并行工作阈值控制
- 模型经 Serde/postcard 保存加载，支持网络检查点
- feature flags 按模块编译，default 即 full

## 适用场景

- 在 Rust 项目中训练分类、回归、聚类模型
- 在 Rust 中构建与训练神经网络
- 用统一指标模块评估模型效果

## 场景标签

 · 领域:机器学习/通用 ML 库

## 证据(README 行号)

> L17: RustyML provides data preprocessing, machine learning models, neural networks, and evaluation metrics.
> L23: - **Models**: supervised learning, unsupervised learning, anomaly detection, sequential networks, and graph network

## 星数曲线

```mermaid
xychart-beta
    title "SomeB1oody/RustyML 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-21", "2026-11-26", "2026-12-05"]
    y-axis "stars" 342 --> 350
    line [345, 343, 345, 346, 347, 348, 349, 349]
```

2026-11-02 345 → 2026-12-05 349（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e055807a8e4a` · [字段定义](../../DATASET.md)*
