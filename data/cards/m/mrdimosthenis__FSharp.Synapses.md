# mrdimosthenis/FSharp.Synapses

⭐ 14 · F# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mrdimosthenis/FSharp.Synapses) · [官网](https://mrdimosthenis.github.io/FSharp.Synapses) · 个人维护

**F# 神经网络库：即插即用训练与预测**

用 F# 编写的神经网络库，支持多层感知机的创建、前向预测、误差反向传播与逐样本训练；网络不可变，fit 返回新网络。提供并行版 prediction/errors/fit、sigmoid/tanh/leakyReLU/identity 激活函数定制、SVG 可视化、JSON 序列化（跨平台兼容），以及 one-hot 与 minmax 数据预处理和 RMSE 评估。以 NuGet 包分发，目标 netstandard2.0，可从 .NET Framework/.NET Core/现代 .NET 调用。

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

- 不可变网络的逐样本训练 fit 与并行版本 parPrediction/parErrors/parFit
- 4 种激活函数定制与权重分布自定义初始化
- JSON 序列化跨平台兼容，可跨 Synapses 实现保存加载
- 内置 one-hot/minmax 编码器（DataPreprocessor）与 RMSE 评估、SVG 网络图

## 适用场景

- 在 F#/.NET 项目中做小型神经网络的训练与预测
- 需要确定性初始化的可复现实验与测试
- 用 SVG 直观查看网络结构与权重
- 对混合离散/连续特征做编码后训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: A plug-and-play **neural networks** library written in **F#**!
> L47:     NeuralNetwork.prediction(neuralNetwork, inputValues)

## 星数曲线

```mermaid
xychart-beta
    title "mrdimosthenis/FSharp.Synapses 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-19 14 → 2026-12-21 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb9a49d50537` · [字段定义](../../DATASET.md)*
