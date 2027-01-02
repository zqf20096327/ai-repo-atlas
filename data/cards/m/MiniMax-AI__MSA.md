# MiniMax-AI/MSA

⭐ 526 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MiniMax-AI/MSA) · 组织维护

**面向 NVIDIA SM100 的稀疏注意力内核库，供长上下文训练推理使用**

MiniMax 开源的稀疏注意力内核实现：MSA 为 NVIDIA SM100 提供稠密 FlashAttention 与 sparse top-k 注意力内核；MSA2 是用于 MiniMax-M4 长上下文训练与推理的块稀疏注意力架构，采用共享 KV、多层前瞻与最大值块评分。仓库含 csrc JIT 与 CuTe-DSL 两条 JIT 编译栈及桥接层，支持 BF16/FP8/NVFP4/FP4，提供 Python API、冒烟测试与基准脚本。要求 NVIDIA SM100 GPU、CUDA Toolkit 与 Python ≥3.10，仅测试 Linux x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- csrc JIT 与 CuTe-DSL 双栈共享一个 Python 包（fmha_sm100）
- 支持 BF16 / FP8 / NVFP4 / FP4 及 paged FP8 decode
- 提供密集、分页、稀疏 prefill/decode 的基准脚本（TSV 输出）
- 社区维护的 nv_dev 分支提供 NVIDIA GPU 训练/推理内核

## 适用场景

- 为 SM100 GPU 上的长上下文模型训练接入稀疏注意力内核
- 对注意力算子做 FP8/BF16 吞吐基准测试
- 将现有稠密注意力调用一行切换到稀疏后端

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **MiniMax Sparse Attention 2 (MSA2)** is the block-sparse attention architecture
> L32: **MSA** (`fmha_sm100`) ships dense FlashAttention and sparse top-k attention
> L52: - **GPU**: NVIDIA SM100.

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MSA 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 433 --> 535
    line [441, 444, 462, 482, 485, 486, 492, 507, 513, 515, 519, 520, 522, 523, 524, 525, 526, 527, 526, 526]
```

2026-12-03 441 → 2027-01-02 526（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `4c7220c48825` · [字段定义](../../DATASET.md)*
