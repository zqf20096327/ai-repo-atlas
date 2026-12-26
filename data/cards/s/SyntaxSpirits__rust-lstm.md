# SyntaxSpirits/rust-lstm

⭐ 24 · Rust · MIT · 推送 2026-11-15 · [GitHub](https://github.com/SyntaxSpirits/rust-lstm) · [官网](https://syntaxspirits.dev/rust-lstm) · 个人维护

**Rust 开发者的 LSTM/GRU 训练库：纯 Rust 实现序列模型训练**

以 Rust crate 形式发布的 LSTM 神经网络库，提供 LSTM、BiLSTM、GRU 多层网络的构建与完整训练能力，包含 BPTT 反向传播、SGD/Adam/RMSprop 三种优化器、12 种学习率调度器、多种 dropout 正则化、早停、JSON/二进制模型持久化，以及 MSE/MAE/交叉熵损失函数。梯度经有限差分校验，并与 PyTorch 输出比对。通过 Cargo.toml 引入，cargo 命令运行示例与测试，MSRV 1.75。适合在 Rust 工程中做序列建模的研究与开发人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LSTM、BiLSTM、GRU 与 Linear 层，完整 BPTT 训练系统
- 12 种学习率调度器与输入/循环/变分 dropout、zoneout 等正则化
- 梯度经有限差分校验，输出与梯度同 PyTorch 比对至 1e-15 量级
- JSON/二进制模型持久化与种子可复现训练

## 适用场景

- 在 Rust 项目中训练 LSTM/GRU 做序列预测
- 需要不依赖 Python 栈的神经网络训练库时引入此 crate
- 做梯度正确性验证或教学演示反向传播实现

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: A comprehensive LSTM (Long Short-Term Memory) neural network library implemented in Rust with complete training capa
> L22: - **LSTM, BiLSTM & GRU Networks** with multi-layer support
> L24: - **Complete Training System** with full backpropagation through time (BPTT)

## 星数曲线

```mermaid
xychart-beta
    title "SyntaxSpirits/rust-lstm 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3cb4dc7cd779` · [字段定义](../../DATASET.md)*
