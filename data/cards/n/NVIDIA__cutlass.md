# NVIDIA/cutlass

⭐ 10,884 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/NVIDIA/cutlass) · [官网](https://docs.nvidia.com/cutlass/index.html) · 组织维护

**面向 CUDA 开发者的高性能线性代数 C++ 模板与 Python DSL**

CUTLASS 提供 CUDA 下实现高性能矩阵乘（GEMM）及相关计算的抽象集合，将层级分解、数据搬运等策略拆分为可复用的模块化组件，支持自定义 tile 尺寸、数据类型与算法策略。自 2017 年起提供 C++ 模板抽象，覆盖多种精度类型并支持 Volta 到 Blackwell 架构；4.x 版本新增 CuTe DSL，以 Python 原生接口编写 CUDA 内核，支持与深度学习框架原生集成。面向学生、研究人员与性能工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CUDA C++ 模板抽象支持 FP64 至 FP4/MXFP 等多种精度类型
- CuTe DSL 提供无需 C++ 专长的 Python 内核编程接口
- 支持 Volta、Turing、Ampere、Ada、Hopper、Blackwell 架构
- 提供 JAX 集成与 Epilogue Fusion Configuration 示例

## 适用场景

- 为深度学习框架编写自定义高性能 GEMM 内核
- 在 NVIDIA GPU 上快速原型化并调优 kernel 设计
- 研究 tensor core 编程模型与硬件层级结构

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: CUTLASS is a collection of abstractions for implementing high-performance matrix-matrix multiplication (GEMM)
> L28: To this rich ecosystem of C++ based kernel programming abstractions, CUTLASS 4 adds CUTLASS DSLs. These are Python 
> L36: We believe it will become an indispensable tool for students, researchers, and performance

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cutlass 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 10773 --> 10894
    line [10783, 10791, 10795, 10800, 10802, 10812, 10816, 10826, 10830, 10829, 10830, 10832, 10833, 10836, 10840, 10845, 10847, 10850, 10854, 10866, 10868, 10873, 10877, 10876, 10877, 10884]
```

2026-12-01 10,783 → 2026-12-31 10,884（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1cd8f2a9dadd` · [字段定义](../../DATASET.md)*
