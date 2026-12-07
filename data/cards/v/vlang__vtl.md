# vlang/vtl

⭐ 176 · V · MIT · 推送 2026-12-03 · [GitHub](https://github.com/vlang/vtl) · [官网](https://vlang.github.io/vtl) · 组织维护

**V 语言张量库：n维数组+自动微分+神经网络训练**

面向 V 语言的纯 V 实现张量库，用于数值计算与机器学习。提供 n 维数组、反向模式自动微分、VSL 支持的线性代数及神经网络模块（Sequential、Linear、Conv2D、LSTM、Attention，多种损失与优化器）。CPU 训练为稳定路径，CUDA 与 Vulkan 后端标记为实验性 opt-in 加速路径；支持 NumPy .npy/.npz/CSV 数据交换及 MNIST/CIFAR-10/IMDB 数据加载器。核心模块无需系统 BLAS/LAPACK，线性代数功能需安装 VSL。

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

- 纯 V 实现：n 维数组、广播、einsum、complex128 存储
- 反向模式自动微分与任意计算图
- VSL 支持的线性代数（matmul、SVD、QR、LU、Cholesky）
- 可选 CUDA/Vulkan 训练后端（实验性）

## 适用场景

- 用 V 语言训练小型神经网络
- 做自动微分与反向传播实验
- 在 V 中读写 NumPy .npy/.npz 数组与数值 CSV

## 场景标签

 · 领域:机器学习/数值计算库

## 证据(README 行号)

> L20: **VTL** is a pure-V tensor library for numerical computing
> L22: VSL, and a full neural network module.
> L66: - **Autograd** — reverse-mode AD; arbitrary computational graphs

## 星数曲线

```mermaid
xychart-beta
    title "vlang/vtl 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 170 --> 177
    line [171, 174, 173, 174, 175, 176, 176]
```

2026-11-07 171 → 2026-12-07 176（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eb6368cb0ae5` · [字段定义](../../DATASET.md)*
