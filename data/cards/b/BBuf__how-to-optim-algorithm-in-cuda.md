# BBuf/how-to-optim-algorithm-in-cuda

⭐ 3,389 · Cuda · 推送 2026-12-26 · [GitHub](https://github.com/BBuf/how-to-optim-algorithm-in-cuda) · 个人维护 · 中文 README

**面向 GPU 开发者的 CUDA kernel 实验与推理优化学习笔记**

作者个人维护的 CUDA 与 LLM 推理系统学习仓库：存放自己的 CUDA 实验代码与配套时延解释笔记（以中文为主），涵盖 reduce/softmax/GEMV 等手写 kernel、CUTLASS/CuTe DSL、Triton、CUDA-MODE 讲座、PTX ISA、PyTorch 内部机制与 ML 系统论文笔记，并附阅读清单与关联仓库。提供两个无需 GPU 的 Python 标准库审计/汇总脚本，nvcc 编译示例则需 CUDA 机器。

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

- reduce v0 到 v8 共九个版本在 A100 上的实测时延数据与源码
- 两个仅依赖 Python 标准库、无需 GPU 即可运行的审计脚本
- 覆盖 CuTe DSL、Triton、PTX ISA 等多层次的笔记与代码目录
- 包含 GB300/H200 上 SGLang kernel 的实测分析

## 适用场景

- 系统学习 CUDA kernel 优化（reduce 各版本演进）
- 查 CuTe、Triton、PTX ISA 的学习笔记与参考资料
- 参考 LLM serving 推理性能的实测分析方法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: I keep the code for my CUDA experiments here, along with the notes I wrote while trying to explain the timings. Most
> L37: - `cuda-kernels/` — handwritten CUDA kernels for reduce, softmax, elementwise, GEMV, indexing, atomic add, upsampli
> L41: - `large-language-model/` — LLM serving, training, and systems optimization notes.

## 星数曲线

```mermaid
xychart-beta
    title "BBuf/how-to-optim-algorithm-in-cuda 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3360 --> 3391
    line [3362, 3363, 3366, 3367, 3370, 3375, 3376, 3377, 3378, 3379, 3380, 3381, 3382, 3384, 3385, 3386, 3387, 3388, 3389, 3389]
```

2026-12-02 3,362 → 2026-12-31 3,389（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1d31d12799ab` · [字段定义](../../DATASET.md)*
