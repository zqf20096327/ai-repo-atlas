# Deepity-HQ/Deepity

⭐ 25 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Deepity-HQ/Deepity) · [官网](https://deepity.dev) · 组织维护

**预测编码神经网络训练引擎，面向研究者替代反向传播**

Deepity 是一个用 C++/CUDA 实现的预测编码（PC）模型训练引擎，通过 Python 包 pydeepity 提供接口，无需编写 C++ 即可定义和训练网络。核心机制：每层仅依据自身局部预测误差更新权重，不存储反向计算图。提供 SimplePCN、DKPPCN、FullPCN 及卷积变体。CPU 引擎已充分测试，CUDA 后端处于早期预发布阶段；源码构建需 CMake、Ninja、C++20 编译器与 BLAS 库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- C++ 核心（SIMD/MKL/OpenBLAS）加 NVIDIA CUDA 后端
- 多种 PCN 变体：SimplePCN、DKPPCN、FullPCN 及卷积变体
- 局部更新不存储反向计算图，学习信号 O(1) 内存
- 提供 MNIST 示例脚本与 ImageNet 级研究脚本

## 适用场景

- 在 Python 中几行代码定义并训练预测编码网络
- 研究局部学习规则在深层网络上的扩展性
- 对比预测编码与反向传播的训练性能

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: **A fast C++ / CUDA engine for training neural networks with predictive coding, a brain-inspired alternative to back
> L19: Deepity is an engine for building and training these networks quickly:
> L21: - **A C++ core** with hand-optimized CPU kernels (SIMD, Intel MKL or OpenBLAS) and a **CUDA backend** for NVIDIA GP

## 星数曲线

```mermaid
xychart-beta
    title "Deepity-HQ/Deepity 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-23 25 → 2026-12-22 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b3ec443d45cc` · [字段定义](../../DATASET.md)*
