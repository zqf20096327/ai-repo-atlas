# libxsmm/libxsmm

⭐ 986 · C · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/libxsmm/libxsmm) · [官网](https://libxsmm.readthedocs.io/) · 组织维护

**面向小尺寸矩阵运算与深度学习原语的 JIT 线性代数库**

提供小尺寸稠密与稀疏线性代数运算库，包含 GEMM、逐元素运算与深度学习常用原语，是 Tensor Processing Primitives（TPP）的参考实现。基于 JIT 代码特化生成内核，支持 Intel SSE/AVX/AVX-512/AMX、AArch64、RISC-V、POWER10 等架构，支持 FP64 到 int1 等多种数据类型。2.0 版将深度学习算子、PyTorch 集成移至配套仓库，核心保留 JIT 后端与 TPP 前端。提供 C/Fortran 接口，可通过 GNU Make/CMake 构建或以 header-only 方式使用，适用于 (MNK)^(1/3)≈64 以内的问题规模。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JIT 代码特化生成内核，无需特殊编译目标标志
- 支持多种架构：Intel SSE/AVX/AVX-512/AMX、AArch64（NEON/SVE/SME）、RISC-V、POWER10
- 支持 FP64 至 int1 等多种数据类型及非标准低精度组合
- 提供经典库 ABI 与 header-only 两种使用方式，C/C++/Fortran 接口

## 适用场景

- 在 HPC 应用中加速小尺寸矩阵乘法
- 为深度学习算子（卷积、归一化、池化等）组合底层原语
- 在 Intel AMX 等新硬件上运行可移植的张量处理原语

## 场景标签

 · 领域:数值计算/高性能计算

## 证据(README 行号)

> L9: LIBXSMM is high performance library for small dense and sparse linear algebra opertions incl. GEMM and elementwise p
> L40: * DL: Deep Learning
> L65: Common operators in deep learning applications (GEMM with activation function fusion, Convolutions with activation 

## 星数曲线

```mermaid
xychart-beta
    title "libxsmm/libxsmm 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 981 --> 988
    line [984, 983, 982, 983, 984, 985, 987, 986, 986]
```

2026-12-03 984 → 2027-01-02 986（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d6f865f982e6` · [字段定义](../../DATASET.md)*
