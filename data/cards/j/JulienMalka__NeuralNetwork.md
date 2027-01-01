# JulienMalka/NeuralNetwork

⭐ 10 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JulienMalka/NeuralNetwork) · 个人维护

**学习用的多层神经网络 Python 实现（MNIST 手写数字分类示例）**

纯 Python 实现的多层前馈神经网络库：NeuralNetwork.py 提供支持任意数量隐层的网络类，内置 backPropagation 与 gradientDescent 训练方法及 propagate/train 等辅助函数，构造函数接受学习率与各层神经元数量。示例用 MNIST 数据训练 784-30-10 结构的网络（随机梯度下降），在测试集上约 95% 准确率。依赖 numpy 与 python-mnist，需手动下载 4 个 MNIST 数据文件放入 Data 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持任意层数与每层神经元数的多层网络构造
- backPropagation 与 gradientDescent 训练方法，train 封装完整训练流程
- 附 MNIST 手写数字分类示例（约 95% 测试集准确率）

## 适用场景

- 学习神经网络反向传播与梯度下降的实现原理
- 用自己的数据训练简单的多层感知机做分类
- 参考 MNIST 示例复现手写数字识别

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: This python project is an implementation of a neural network with a general number of hidden layers. One of the impl
> L9: It has a backPropagation and a gradientDescent method to train it.
> L11: The Main file is using the MNIST database to train a NeuronalNetwork with 30 neurons in the hidden layer, 28*28 neu

## 星数曲线

```mermaid
xychart-beta
    title "JulienMalka/NeuralNetwork 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2e31121bce20` · [字段定义](../../DATASET.md)*
