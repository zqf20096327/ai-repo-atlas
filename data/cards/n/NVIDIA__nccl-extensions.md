# NVIDIA/nccl-extensions

⭐ 83 · Cuda · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/NVIDIA/nccl-extensions) · 组织维护

**面向 AI 工作负载的 NCCL 通信扩展库，加速分布式张量通信**

NVIDIA 维护的通信模式库，基于 NCCL Device/Host API 构建，为 MoE token 路由、强化学习权重 rollout、序列并行等 AI 工作负载提供加速张量通信的原语。包含专家并行 dispatch/combine（nccl_ep）、跨进程组零拷贝张量重分片（nccl_m2n）、张量轴 all-to-all（nccl_nd）三个 C++/CUDA 库，并提供 Python 绑定包。当前处于持续开发中，内容可能变更。提供 PyPI 预编译 wheel（x86-64/aarch64，CPython 3.10–3.14，按 CUDA 12/13 选择 extra），也可 git clone 源码经 make 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- nccl_ep：基于 NCCL Device API（LSA/GIN）的 MoE token 路由 dispatch/combine 原语
- nccl_m2n：基于 Window API 的单次零拷贝张量重分片（训练/推理进程组之间）
- Python 绑定以 nccl.ep / nccl.m2n 暴露功能
- PyPI 预编译 wheel 覆盖 CUDA 12 与 CUDA 13

## 适用场景

- 为 MoE 训练加速 expert 并行的 token dispatch/combine
- 训练与推理进程组之间的张量重分片传输
- Ulysses 序列/头并行的 all-to-all 重分布
- 需要自行编译 NCCL 扩展的分布式训练框架开发

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: NCCL Extensions is a repository of communication patterns for AI use cases,
> L4: built on top of NCCL device and host APIs. It speeds up tensor communication
> L14: Optimized dispatch and combine primitives for Mixture-of-Experts (MoE) token

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nccl-extensions 星数(近 13 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-29"]
    y-axis "stars" 69 --> 84
    line [70, 71, 72, 73, 70, 76, 77, 78, 79, 80, 82, 83, 83]
```

2026-10-26 70 → 2026-11-29 83（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cc596262e819` · [字段定义](../../DATASET.md)*
