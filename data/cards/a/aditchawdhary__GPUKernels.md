# aditchawdhary/GPUKernels

⭐ 21 · Cuda · 推送 2026-12-15 · [GitHub](https://github.com/aditchawdhary/GPUKernels) · 个人维护

**CUDA GPU 内核实现与原理学习集，覆盖注意力与 GEMM**

以笔记加代码的形式收录 CUDA C++ GPU 内核实现，主题覆盖并行算法基础、深度学习原语、Transformer 架构与 LLM 推理优化；README 内含 CUDA 内置变量（threadIdx/blockIdx/blockDim/gridDim/warpSize）的行为说明与代码示例，以及矩阵乘法、注意力等实现目录，并附 Anthropic、Modal 的行业与研究博客链接。面向希望理解 GPU 编程与算子实现的读者，README 未提供安装或构建步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 讲解 CUDA 内置变量（threadIdx/blockIdx 等）的语义与启动配置关系
- 覆盖 attention、GEMM、卷积、融合算子等内核实现
- 汇总 Anthropic 与 Modal 的 CUDA/Flash Attention 博客资源

## 适用场景

- 学习 CUDA 编程的内置变量与线程组织
- 查阅矩阵乘法与注意力算子的 CUDA 实现
- 按博客清单延伸阅读 GPU 推理优化资料

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: - CUDA provides built-in variables automatically inside device code. They are read-only (you cannot assign/write val
> L40: ## Matrix Multiplication
> L42: ## Industry blogs and Research blogs

## 星数曲线

```mermaid
xychart-beta
    title "aditchawdhary/GPUKernels 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 22
    line [10, 11, 12, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-28 10 → 2026-12-23 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7f131d101cbf` · [字段定义](../../DATASET.md)*
