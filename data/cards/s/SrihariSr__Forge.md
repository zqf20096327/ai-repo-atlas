# SrihariSr/Forge

⭐ 24 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/SrihariSr/Forge) · 个人维护

**从零实现的 ML 框架：Python 自动微分 + 生成 C 的编译器**

Forge 是用 Python 从零编写的机器学习库，核心无 PyTorch/TensorFlow/NumPy 依赖：包含反向模式自动微分引擎、define-by-run 类型化张量后端、Module 式神经网络框架，以及基于该引擎构建的 decoder-only transformer（多头因果自注意力、LayerNorm、GELU、pre-norm 残差块）。其深度学习编译器分析计算图、执行算子融合、生成 C 源码并经 gcc 编译、ctypes 回载运行。矩阵乘法按机器硬件与问题规模分派到 Metal、cuBLAS、rocBLAS、Apple Accelerate 或纯 Python 回退。面向学习实现原理与训练小型 GPT 的开发者，pip 安装，核心零依赖。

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

- 核心零依赖的可微分张量库与自动参数注册的神经网络框架
- 深度学习编译器：算子融合计划、生成 C、gcc 编译、ctypes 加载
- 矩阵乘多后端分派：Metal/cuBLAS/rocBLAS/Accelerate/纯 Python
- 手写 CUDA/HIP 矩阵乘内核及 ARM64 NEON、Apple M4 SME 内核

## 适用场景

- 训练字符级小型 GPT 模型并观察训练过程样本
- 在无 NumPy/PyTorch 环境下做自动微分实验
- 学习算子融合与手写 GPU 内核的优化思路
- 在 Apple silicon 上测试 SME 矩阵乘性能

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: A machine learning library written from scratch in Python, with a deep learning compiler that generates C.
> L10: No PyTorch, no TensorFlow, no NumPy in the core. Every operation, from the autograd engine to the attention mechani
> L24: **A deep learning compiler.** A separate front end that builds a graph, plans operator fusion, generates C source, 

## 星数曲线

```mermaid
xychart-beta
    title "SrihariSr/Forge 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `957a4f07ff95` · [字段定义](../../DATASET.md)*
