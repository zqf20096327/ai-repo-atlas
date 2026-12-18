# SomeB1oody/RustyML

⭐ 349 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SomeB1oody/RustyML) · 个人维护 · 中文 README

**纯 Rust 实现的机器学习与深度学习库**

以 Rust crate 形式发布的机器学习与深度学习库，覆盖数据预处理、经典 ML 模型、神经网络与评估指标。底层使用 ndarray 与自身数值内核，部分内核通过 Rayon 并行执行，并用工作阈值控制串行/并行路径选择。支持 set_global_seed 随机种子、Serde+postcard 保存/加载模型、网络 checkpoint。通过 feature flags 模块化编译（machine_learning、neural_network、utils、metrics、math 等），默认启用 full。MSRV 为 Rust 1.89+；项目处于活跃开发期，1.0.0 前小版本可能更改 API。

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

- 纯 Rust 实现，基于 ndarray 与并行数值内核（Rayon）
- 模型覆盖监督/无监督学习、异常检测、序列网络与图网络
- Serde+postcard 保存加载模型与 checkpoint 机制
- feature flags 模块化编译，默认启用 full

## 适用场景

- 在 Rust 项目中训练和使用经典 ML 模型
- 构建与训练神经网络及图网络
- 对模型输出计算回归/分类/聚类评估指标
- 保存与加载已拟合的模型状态

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: A machine learning and deep learning library written in **pure Rust**.
> L17: RustyML provides data preprocessing, machine learning models, neural networks, and evaluation metrics.
> L23: - **Models**: supervised learning, unsupervised learning, anomaly detection, sequential networks, and graph network

## 星数曲线

```mermaid
xychart-beta
    title "SomeB1oody/RustyML 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-12-18"]
    y-axis "stars" 346 --> 350
    line [347, 348, 349, 349]
```

2026-11-19 347 → 2026-12-18 349（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e17ed710797c` · [字段定义](../../DATASET.md)*
