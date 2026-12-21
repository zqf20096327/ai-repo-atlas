# Adebayodamilola20/autograd-engine

⭐ 11 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Adebayodamilola20/autograd-engine) · 个人维护

**从零实现的反向模式自动微分引擎，配套教学推导**

纯 Python 从零实现的反向模式自动微分引擎，包含标量 Value 引擎、张量引擎、MLP/Transformer/脉冲网络组件、SGD/Adam 等优化器与完整训练循环，不依赖 PyTorch/TensorFlow/JAX。用它训练的 MNIST 分类器达到 97.63% 测试准确率，附 999 个测试（含 183 项有限差分梯度检查）与 21 章文档逐个推导导数规则，另提供网页交互式数字识别演示与字符级语言模型训练命令。面向想从数学层面理解反向传播原理的学习者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现标量与张量双引擎，无需 PyTorch/TensorFlow/JAX
- 183 项有限差分梯度检查覆盖算子、激活、损失与全网络参数梯度
- 内置 GPT 架构 Transformer（多头因果自注意力、LayerNorm、BPE 分词）
- SVG 计算图可视化零依赖，另有 DOT 导出

## 适用场景

- 学习反向传播与自动微分的底层数学原理
- 在自己的文本上训练小型字符级语言模型
- 通过网页 demo 手写数字并查看逐层激活值

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: **An automatic differentiation engine built from scratch, and a neural network trained with it to 97.63% on MNIST.**
> L5: No PyTorch. No TensorFlow. No JAX. The computational graph, the backward pass,
> L183: **Neural networks**: `Module`, `Parameter`, `Neuron`, `Layer`, `MLP`, with

## 星数曲线

```mermaid
xychart-beta
    title "Adebayodamilola20/autograd-engine 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 11, 11]
```

2026-11-29 10 → 2026-12-21 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8331ec5540f7` · [字段定义](../../DATASET.md)*
