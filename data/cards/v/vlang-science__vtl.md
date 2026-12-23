# vlang-science/vtl

⭐ 176 · V · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vlang-science/vtl) · [官网](https://vlang-science.github.io/vtl/) · 组织维护

**V 语言开发者的纯 V 张量库与神经网络训练模块**

以 V 语言编写的数值计算与机器学习张量库，提供 N 维数组、反向模式自动微分、线性代数（经 VSL）及神经网络模块（Sequential、Linear、Conv2D、LSTM、Attention 等层与多种损失/优化器）。CPU 路径为默认，CUDA 与 Vulkan 为可选实验性加速后端；支持 NumPy .npy/.npz 与 CSV 数据读写、MNIST/CIFAR-10/IMDB 数据加载器。通过 v install 安装，需配合 V 编译器，LA 功能依赖 VSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 V 实现的 N 维张量与 einsum、broadcast、复数运算
- 反向模式自动微分，支持任意计算图
- 神经网络模块含层、损失、优化器、数据加载器与模型序列化
- CPU/CUDA/Vulkan 多后端，CUDA 与 Vulkan 为实验性 opt-in

## 适用场景

- 用 V 语言训练小型神经网络
- 在 V 项目中做张量运算与线性代数
- 迁移 NumPy 数值计算代码到 V 生态

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L20: **VTL** is a pure-V tensor library for numerical computing
> L22: VSL, and a full neural network module.
> L69: - **Autograd** — reverse-mode AD; arbitrary computational graphs

## 星数曲线

```mermaid
xychart-beta
    title "vlang-science/vtl 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-23"]
    y-axis "stars" 175 --> 177
    line [176, 176]
```

2026-12-10 176 → 2026-12-23 176（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e26cc7d5b70b` · [字段定义](../../DATASET.md)*
