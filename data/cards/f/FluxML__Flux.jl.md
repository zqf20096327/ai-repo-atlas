# FluxML/Flux.jl

⭐ 4,758 · Julia · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/FluxML/Flux.jl) · [官网](https://fluxml.ai/) · 组织维护

**Julia 语言机器学习库：构建与训练神经网络**

Flux 是一个纯 Julia 实现的机器学习库，基于 Julia 原生的 GPU 支持与自动微分构建轻量抽象。提供 MLP、卷积、循环、注意力等层与损失函数；可通过 Reactant 将训练与推理编译为 XLA 程序；支持 NVIDIA、AMD、Apple 硬件的 GPU 训练及基于 MPI/NCCL 的分布式训练；自动微分引擎可选 Zygote、Enzyme 或 Mooncake；随附 Metalhead.jl 的视觉、语言与图像生成预训练模型。要求 Julia 1.10 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MLP、卷积、循环、注意力等常用层与损失函数
- 通过 Reactant 编译训练与推理过程
- 支持 NVIDIA、AMD、Apple 硬件的 GPU 训练与分布式训练
- 自动微分引擎可选 Zygote、Enzyme、Mooncake

## 适用场景

- 在 Julia 中构建和训练神经网络模型
- 在 GPU 上进行训练与推理
- 使用 MPI/NCCL 做分布式训练
- 复用视觉与语言预训练模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Flux is an elegant approach to machine learning. It's a 100% pure-Julia stack, and provides lightweight abstractions
> L9: - **Layers and losses** for MLPs, convolutional, recurrent and attention models, with normalisation, pooling, embedd
> L11: - **GPU support** for NVIDIA, AMD and Apple hardware, see the GPU guide.

## 星数曲线

```mermaid
xychart-beta
    title "FluxML/Flux.jl 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4754 --> 4760
    line [4757, 4756, 4755, 4756, 4757, 4759, 4758, 4757, 4756, 4757, 4758, 4758]
```

2026-12-03 4,757 → 2027-01-02 4,758（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0a35ba0a75c2` · [字段定义](../../DATASET.md)*
