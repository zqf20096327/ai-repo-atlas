# NVIDIA/cutlass

⭐ 10,812 · C++ · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/NVIDIA/cutlass) · [官网](https://docs.nvidia.com/cutlass/index.html) · 组织维护

**CUDA 高性能线性代数（GEMM）C++ 模板与 Python DSL 库**

NVIDIA 维护的 CUDA 线性代数抽象库，自 2017 年起提供 C++ 模板实现高性能 GEMM 及相关计算，覆盖多种精度类型（FP64 至 FP4/MXFP4）并面向 Volta 到 Blackwell/Rubin 架构。4.x 引入 CuTe DSL，提供 Python 原生接口编写 CUDA 内核，可编译速度更快并与深度学习框架集成；另提供 IKET 主机剖析器等配套工具（独立安装包）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- C++ 模板与 CuTe Python DSL 两种编写高性能 CUDA 内核的途径
- 支持 FP64/FP32/TF32/FP16/BF16/FP8/FP4/MXFP 等多种精度类型
- 覆盖 Volta、Turing、Ampere、Ada、Hopper、Blackwell、Rubin 架构
- 支持 JAX 集成（jax.vmap、cutlass_call）与 epilogue 融合配置

## 适用场景

- 为深度学习框架编写高性能 GEMM 内核
- 在 NVIDIA GPU 上做矩阵乘法与线性代数算子开发
- 用 CuTe DSL 快速原型化 kernel 设计并投入生产

## 场景标签

 · 领域:深度学习/GPU 计算基础设施

## 证据(README 行号)

> L8: CUTLASS is a collection of abstractions for implementing high-performance matrix-matrix multiplication (GEMM)
> L28: To this rich ecosystem of C++ based kernel programming abstractions, CUTLASS 4 adds CUTLASS DSLs. These are Python 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cutlass 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 10635 --> 10828
    line [10651, 10710, 10719, 10724, 10727, 10730, 10732, 10734, 10741, 10744, 10747, 10749, 10752, 10756, 10760, 10773, 10778, 10782, 10784, 10783, 10791, 10795, 10800, 10802, 10812]
```

2026-11-07 10,651 → 2026-12-07 10,812（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `35a4b74b80f2` · [字段定义](../../DATASET.md)*
