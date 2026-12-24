# BBuf/how-to-optim-algorithm-in-cuda

⭐ 3,384 · Cuda · 推送 2026-12-12 · [GitHub](https://github.com/BBuf/how-to-optim-algorithm-in-cuda) · 个人维护

**CUDA kernel 与 LLM 推理优化学习笔记库**

以教程与实验笔记形式组织的 CUDA 优化学习资料：提供 reduction kernel 从 v0 到 v8 的九个版本实验与 A100 计时数据、RMSNorm 精度问题追踪、H200 BF16 投影 kernel 计时研究，以及覆盖 CuTe、Triton、PTX、PyTorch、分布式训练与推理的带注释阅读清单。三条阅读路线配练习将内存剖析、CuTe layout 与推理调度连接到可运行示例。需要 CUDA 机器编译运行实验代码。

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

- reduction kernel v0–v8 九版本实验与 A100 计时分析
- 覆盖 CuTe、Triton、PTX ISA、PyTorch、ML 系统的注释阅读清单
- 三条带练习的阅读路线连接到可运行示例
- H200 skinny BF16 投影研究含 per-shape kernel 名与 SGLang 计时

## 适用场景

- 系统学习 CUDA kernel 优化并动手跑 reduction 实验
- 查阅 CuTe、Triton、GEMM、TMA 等主题的学习笔记
- 排查 LLM 推理中的数值精度问题

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: - **Find a paper or engineering blog.** Browse the annotated reading list on CuTe, Triton, PTX, PyTorch, distributed
> L7: Three reading routes with exercises connect memory profiling, CuTe layouts and inference dispatch to runnable exampl
> L46: Actively curated around CUDA kernels, LLM inference optimization, and AI infrastructure. Older Chinese-language not

## 星数曲线

```mermaid
xychart-beta
    title "BBuf/how-to-optim-algorithm-in-cuda 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3356 --> 3386
    line [3358, 3360, 3361, 3362, 3363, 3366, 3367, 3370, 3375, 3376, 3377, 3378, 3379, 3380, 3381, 3382, 3384, 3384]
```

2026-11-25 3,358 → 2026-12-24 3,384（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2cf3ecd36cbe` · [字段定义](../../DATASET.md)*
