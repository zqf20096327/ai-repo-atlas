# vlang-science/vtl

⭐ 176 · V · MIT · 推送 2026-12-10 · [GitHub](https://github.com/vlang-science/vtl) · [官网](https://vlang-science.github.io/vtl/) · 组织维护

**纯 V 语言的张量库：N 维数组、自动微分与神经网络训练**

VTL 是面向数值计算和机器学习的纯 V 张量库：提供 N 维数组、反向模式自动微分、VSL 支持的线性代数、FFT、统计、CSV/NumPy 读写，以及含 Linear、Conv2D、LSTM、Attention 层与 Adam 等优化器的完整神经网络模块。CPU 训练路径为稳定接口，CUDA 与 Vulkan 为可选的实验性加速后端。通过 `v install vtl` 安装，线性代数功能需安装 VSL，附带数据集加载器和迁移文档，供 V 语言使用者训练小型神经网络。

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

- 纯 V 实现：N 维张量、einsum、complex128 存储与反向模式自动微分
- 神经网络模块含 Linear/Conv2D/LSTM/Attention 层与 Adam/AdamW/SGD 等优化器
- VSL 支持的线性代数（SVD、QR、LU、Cholesky）与可选 CUDA/Vulkan 后端
- MNIST、CIFAR-10、IMDB 数据集加载器与 INT8 量化推理 API

## 适用场景

- 在 V 项目中做张量运算与线性代数计算
- 训练小型神经网络并实验自动微分
- 用 CUDA/Vulkan 路径试验 GPU 加速训练
- 读写 NumPy .npy/.npz 与 CSV 数据

## 场景标签

 · 领域:机器学习框架/科学计算库

## 证据(README 行号)

> L20: **VTL** is a pure-V tensor library for numerical computing
> L21: and machine learning — n-dimensional arrays, autograd, linear algebra via
> L22: VSL, and a full neural network module.
> L24: Train small neural networks, experiment with autograd, and use VSL-backed CPU,

## 星数曲线

```mermaid
xychart-beta
    title "vlang-science/vtl 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 175 --> 177
    line [176, 176]
```

2026-12-10 176 → 2026-12-11 176（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `408744ac7c68` · [字段定义](../../DATASET.md)*
