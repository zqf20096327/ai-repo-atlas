# tanaymetry/leanpass

⭐ 5 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/tanaymetry/leanpass) · [官网](https://leanpass.vercel.app) · 个人维护

**轻量 NumPy 自动微分库，用于小规模神经网络实验与教学**

基于 NumPy 的反向模式自动微分库，提供 Tensor 对象、算术与矩阵运算、ReLU/sigmoid/softmax/GELU 等激活函数、线性层与 MLP、mse/cross_entropy/BCE 损失、带动量与 L2 的 SGD 及 Adam、Dropout、参与自动微分的索引切片。定位为易读、可审查的实现，面向教学与原型实验；附四个示例脚本与文档站。自述核心 API 已稳定，仅依赖 NumPy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tensor 对象反向模式自动微分，仅依赖 NumPy
- 内置 MLP、激活函数、损失与 SGD/Adam 优化器
- SGD 支持动量与 L2 weight decay，含 Dropout
- 附分类/XOR/MNIST-lite/回归四个可运行示例

## 适用场景

- 学习自动微分的工作原理
- 教学场景演示神经网络训练
- 小规模原型实验与梯度检查

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: Leanpass is a lightweight, transparent NumPy-based autodiff library for small neural network experiments. It is des
> L47: - Tensor objects with reverse-mode autodiff

## 星数曲线

```mermaid
xychart-beta
    title "tanaymetry/leanpass 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-26 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `630fa13a4408` · [字段定义](../../DATASET.md)*
