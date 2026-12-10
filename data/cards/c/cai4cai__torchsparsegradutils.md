# cai4cai/torchsparsegradutils

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/cai4cai/torchsparsegradutils) · [官网](https://torchsparsegradutils.readthedocs.io/en/latest/) · 组织维护

**PyTorch 稀疏张量梯度保留运算工具库**

提供一组针对 PyTorch 稀疏张量的工具函数：保留稀疏性的矩阵乘法与自动微分、log-sumexp 等数值稳定归约、稀疏线性方程组求解（内置 BICGSTAB/CG/GMRES/LSMR/MINRES 等纯 PyTorch 迭代求解器）、稀疏多元正态分布、nD 体数据的成对空间编码器，以及兼容 DGL/PyG 的 segment_mm/gather_mm 图操作。面向需要在训练中处理稀疏矩阵并保留稀疏梯度的开发者，弥补 PyTorch 稀疏生态缺失的部分运算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- sparse_mm 等运算在反向传播中保留稀疏梯度
- 内置无外部依赖的纯 PyTorch 迭代求解器（CG/BICGSTAB/GMRES/LSMR/MINRES）
- 可选 CuPy/JAX 稀疏求解器后端封装
- 稀疏多元正态分布与体数据成对空间编码器

## 适用场景

- 在 PyTorch 训练管线中对稀疏矩阵做可微分的乘法或求解
- 为医学影像等体数据构建局部空间邻接编码
- 在不引入 DGL 依赖的情况下运行图网络的 segment_mm 操作

## 场景标签

 · 领域:深度学习/科学计算工具库

## 证据(README 行号)

> L5: A comprehensive collection of utility functions to work with PyTorch sparse tensors, ensuring memory efficiency and 
> L114: - **PyTorch**: ≥ 2.5 (≥ 2.4 for indexed operations)
> L116: - **Hardware**: CPU and CUDA GPU support

## 星数曲线

```mermaid
xychart-beta
    title "cai4cai/torchsparsegradutils 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-11 41 → 2026-12-10 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cc31100738b3` · [字段定义](../../DATASET.md)*
