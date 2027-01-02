# tensorpack/tensorpack

⭐ 6,276 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/tensorpack/tensorpack) · 个人维护

**面向研究者的 TensorFlow 神经网络训练接口**

基于图模式 TensorFlow 的高层训练接口，定位为训练速度与灵活性优先的 API：内置多 GPU/分布式数据并行训练策略，提供 dataflow 纯 Python 数据加载流水线与自动并行化；示例以复现已发表论文为主（ImageNet 分类、COCO 检测、GAN 变体、DQN/A3C、LSTM-CTC 等），model-zoo 提供可复用实现。不是模型包装器，只含少量常用层，可混用任意 TF 符号函数（tf.layers/Keras/slim 等）。依赖 Python 3.3+ 与 TensorFlow ≥1.5；TF2 下走 TF1 兼容模式，部分示例尚未迁移；作者声明尚不稳定，需固定版本号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 开箱即用的数据并行多 GPU/分布式训练策略
- tensorpack.dataflow 纯 Python 数据加载与自动并行化
- 示例以论文复现为主（ResNet/Mask R-CNN/GAN/DQN/A3C 等）
- 非模型包装器，可混用 tf.layers/Keras/slim/tflearn 等符号函数

## 适用场景

- 在多 GPU/分布式环境训练 CNN 等模型并追求训练吞吐
- 复现计算机视觉、强化学习、语音/NLP 方向的论文结果
- 只把 dataflow 当作独立数据处理库使用

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Tensorpack is a neural network training interface based on graph-mode TensorFlow.
> L12: 1. Focus on __training speed__.
> L25: 3. Focus on reproducible and flexible research:

## 星数曲线

```mermaid
xychart-beta
    title "tensorpack/tensorpack 星数(近 3 点)"
    x-axis ["2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6275 --> 6278
    line [6277, 6276, 6276]
```

2026-12-23 6,277 → 2027-01-02 6,276（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eb4599788f7d` · [字段定义](../../DATASET.md)*
