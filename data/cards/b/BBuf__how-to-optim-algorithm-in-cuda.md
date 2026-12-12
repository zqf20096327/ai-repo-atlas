# BBuf/how-to-optim-algorithm-in-cuda

⭐ 3,375 · Cuda · 推送 2026-12-10 · [GitHub](https://github.com/BBuf/how-to-optim-algorithm-in-cuda) · 个人维护 · 中文 README

**CUDA kernel 优化与 LLM 推理的学习笔记合集**

以笔记与实验代码形式组织的学习仓库：覆盖手写 CUDA kernel（reduce 从 v0 到 v8 的九个变体及 A100 实测计时）、RMSNorm 精度问题排查、CUTLASS/CuTe DSL、Triton、PTX ISA、PyTorch 内部机制、LLM serving 与推理优化、ML 系统论文笔记等 11 个目录。提供三条带练习的阅读路线，kernel 需在 CUDA 机器上用 nvcc 编译运行。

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

- reduce kernel v0 到 v8 的九个变体及 A100 计时表与逐步分析
- RMSNorm 精度问题溯源笔记与推理 notebook
- CuTe、Triton、PTX ISA 等带注释的阅读清单
- H200 skinny BF16 projection 研究含逐 shape 内核名与 SGLang 计时

## 适用场景

- 学习 CUDA reduction、GEMV 等核子的优化手法
- 排查 LLM 推理中的数值精度问题
- 按主题查找 GPU 架构与 ML 系统论文及工程博客

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: - **Find a paper or engineering blog.** Browse the annotated reading list on CuTe, Triton, PTX, PyTorch, distributed
> L26: - `cuda-kernels/` — handwritten CUDA kernels for reduce, softmax, elementwise, GEMV, indexing, atomic add, upsampli
> L32: - `papers/` — GPU architecture and ML systems paper notes.

## 星数曲线

```mermaid
xychart-beta
    title "BBuf/how-to-optim-algorithm-in-cuda 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3346 --> 3377
    line [3348, 3350, 3352, 3354, 3355, 3356, 3358, 3360, 3361, 3362, 3363, 3366, 3367, 3370, 3375, 3375]
```

2026-11-13 3,348 → 2026-12-12 3,375（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a44846ac036c` · [字段定义](../../DATASET.md)*
