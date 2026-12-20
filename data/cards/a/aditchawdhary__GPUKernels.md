# aditchawdhary/GPUKernels

⭐ 20 · Cuda · 推送 2026-12-15 · [GitHub](https://github.com/aditchawdhary/GPUKernels) · 个人维护

**CUDA C++ GPU 内核学习实现集：覆盖注意力/GEMM/卷积**

一组 CUDA C++ 编写的 GPU 内核实现集合，主题涵盖并行算法基础、深度学习算子、transformer 架构与 LLM 推理优化，包括注意力、GEMM、卷积、融合算子等。README 以逐主题讲解形式组织，如内置变量（threadIdx/blockIdx/blockDim/gridDim）的语义与启动配置、矩阵乘法等，配有 cuda 代码片段与图示。面向学习 CUDA 与 GPU 高性能计算实现的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CUDA 内核实现覆盖 attention、GEMM、卷积、融合算子
- 讲解内置变量（threadIdx/blockIdx/blockDim/gridDim）与启动配置
- 主题包含 LLM 推理优化与 Flash Attention

## 适用场景

- 学习 CUDA 并行编程与 GPU 内核编写
- 参考注意力与 GEMM 等算子的 CUDA 实现
- 了解 LLM 推理优化相关的内核技术

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L40: ## Matrix Multiplication

## 星数曲线

```mermaid
xychart-beta
    title "aditchawdhary/GPUKernels 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 9 --> 21
    line [10, 11, 12, 16, 17, 18, 19, 20, 20]
```

2026-11-28 10 → 2026-12-20 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `537fef62866e` · [字段定义](../../DATASET.md)*
