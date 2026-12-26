# jdermody/brightwire

⭐ 129 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jdermody/brightwire) · [官网](https://github.com/jdermody/brightwire/wiki) · 个人维护

**面向 .NET 开发者的机器学习库，支持 MKL 与 CUDA GPU 加速**

.NET 10 类库形式的机器学习库，自带向量化线性代数实现，可开箱运行；可选安装 MKL 包获得 Intel CPU 加速，或安装 CUDA 包在 NVIDIA GPU 上计算（需 Kepler 及以上显卡并安装 CUDA Toolkit）。功能覆盖前馈/卷积/循环（LSTM、GRU）等神经网络，朴素贝叶斯与马尔可夫模型，K 均值等无监督方法，决策树与随机森林，以及堆叠集成和 KNN。通过 NuGet 安装，附分类、语言模型、情感分析等教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持前馈、卷积、seq2seq 及 LSTM/GRU 等多种神经网络架构
- 可选 MKL（CPU）与 CUDA（GPU）计算后端
- 覆盖贝叶斯、聚类、决策树、随机森林、KNN 等传统 ML 方法
- 通过 NuGet 包安装，自带线性代数实现可开箱运行

## 适用场景

- 在 .NET 项目中训练神经网络做分类与序列建模
- 有 NVIDIA GPU 时用 CUDA 加速模型训练
- 文本聚类、情感分析等机器学习任务
- MNIST 手写数字识别等教程式学习场景

## 场景标签

 · 领域:机器学习框架/库

## 证据(README 行号)

> L3: *Bright Wire* is an extensible machine learning library for .NET with optional MKL and GPU support (via CUDA).
> L59: ### Neural Networks

## 星数曲线

```mermaid
xychart-beta
    title "jdermody/brightwire 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 128 --> 130
    line [129, 129]
```

2026-11-27 129 → 2026-12-26 129（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9d41ba880f3d` · [字段定义](../../DATASET.md)*
