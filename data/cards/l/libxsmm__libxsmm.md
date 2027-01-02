# libxsmm/libxsmm

⭐ 986 · C · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/libxsmm/libxsmm) · [官网](https://libxsmm.readthedocs.io/) · 组织维护

**面向深度学习与HPC的小型稠密/稀疏矩阵运算库**

LIBXSMM 是一个以 JIT 代码特化为核心的 C/Fortran 库，提供小型稠密与稀疏线性代数运算（GEMM、逐元素原语）及深度学习原语，是 Tensor Processing Primitives（TPP）的参考实现。面向需要高效矩阵运算的开发者与 HPC/深度学习应用。支持 Intel SSE/AVX/AVX-512/AMX、AArch64、RISC-V、POWER10 等架构；GEMM 支持 FP64 至 int1 等多种数据类型。2.0 版将深度学习算子（LIBXSMM-DNN）、PyTorch 集成等移至配套仓库，核心保留库本体、JIT 后端与 TPP 前端。内核适用范围以 (MNK)^(1/3)≤64 的小尺寸为主。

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

- JIT 代码特化生成，一次构建多架构部署，无需特殊目标编译标志
- 支持 Intel AVX-512/AMX、AArch64 NEON/SVE/SME、RISC-V RVV、POWER10 等架构
- GEMM 支持 FP64/FP32/FP16/bfloat16 到 int1 的多种数据类型
- 提供 GNU Make 与 CMake 构建，另有 header-only 用法

## 适用场景

- 深度学习中卷积、全连接层等算子的高效底层实现
- HPC 程序中调用小型矩阵乘法与稀疏运算
- 基于 TPP 编程抽象开发可移植的计算内核

## 场景标签

 · 领域:数值计算/深度学习基础设施

## 证据(README 行号)

> L9: LIBXSMM is high performance library for small dense and sparse linear algebra opertions incl. GEMM and elementwise p
> L38: * TPP: Tensor Processing Primitives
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `09f954f257a5` · [字段定义](../../DATASET.md)*
