# libxsmm/libxsmm

⭐ 987 · C · BSD-3-Clause · 推送 2026-12-27 · [GitHub](https://github.com/libxsmm/libxsmm) · [官网](https://libxsmm.readthedocs.io/) · 组织维护

**面向小矩阵与稀疏运算的高性能线性代数库**

LIBXSMM 提供小尺寸稠密与稀疏矩阵运算（GEMM、BRGEMM、逐元素操作）的高性能实现，是 Tensor Processing Primitives (TPP) 的参考实现，供深度学习与 HPC 工作负载组合出卷积、全连接、归一化、池化等算子。核心机制是 JIT 代码特化生成，支持一次构建多架构部署，数据类型覆盖 FP64 至 int1 及多种 MX 低精度格式。通过 GNU Make 或 CMake 构建，也提供发行版预编译包。限制：GEMM 适用规模约 (MNK)^(1/3)<=64，不支持多级 blocking，部分 GEMM 参数受限；v2.0 起深度学习算子移至 LIBXSMM-DNN 伴随仓库。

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

- JIT 代码特化生成，无需特殊编译目标标志即可利用可用性能
- 支持 x86 (SSE/AVX/AVX-512/AMX)、AArch64、RISC-V、POWER10 多架构
- 数据类型覆盖 FP64/FP32/FP16/bfloat16 到 int1 及 MXBF8/MXFP4 等低精度格式
- 提供 C/C++ 与 Fortran 接口，支持 Classic ABI 与 Header-Only 两种使用方式

## 适用场景

- 为深度学习或 HPC 代码加速小尺寸矩阵乘法与逐元素运算
- 基于 TPP 原语组合实现卷积、归一化、池化等上层算子
- 在不指定架构编译标志的情况下跨 x86/ARM/RISC-V 部署内核

## 场景标签

 · 领域:HPC/深度学习底层计算

## 证据(README 行号)

> L9: LIBXSMM is high performance library for small dense and sparse linear algebra opertions incl. GEMM and elementwise p
> L11: **LIBXSMM 2.0**: This major release repositions LIBXSMM as the reference implementation of Tensor Processing Primit

## 星数曲线

```mermaid
xychart-beta
    title "libxsmm/libxsmm 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-26", "2026-12-28"]
    y-axis "stars" 981 --> 988
    line [984, 983, 984, 983, 982, 983, 984, 985, 987, 987]
```

2026-11-29 984 → 2026-12-28 987（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c97b9e732703` · [字段定义](../../DATASET.md)*
