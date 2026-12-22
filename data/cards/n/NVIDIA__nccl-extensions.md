# NVIDIA/nccl-extensions

⭐ 93 · Cuda · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/NVIDIA/nccl-extensions) · 组织维护

**面向 AI 场景的 NCCL 通信扩展库，加速 MoE/RL 张量通信**

NVIDIA 维护的通信模式仓库，在 NCCL device/host API 之上构建四个组件：MoE token 路由的 expert-parallel dispatch/combine 原语、训练与推理进程组之间的零拷贝张量重分片、N 维张量实验性集合通信、带超时与容错成员收缩的集合通信（含 torch.distributed 后端）。提供 Python 绑定与 PyPI 预编译 wheel（Linux x86-64/aarch64，CPython 3.10–3.14），也可从源码 make 构建；运行依赖 CUDA，EP 组件运行时编译 kernel，旧版 NCCL 在启动时被拒绝。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- nccl_ep：基于 Device API 的 MoE token dispatch/combine 原语
- nccl_m2n：两个不相交 GPU 进程组间单次零拷贝张量重分片
- nccl_ft：容错集合通信，返回贡献 rank 集合而非挂起，并提供 torch.distributed 后端
- PyPI 预编译 wheel 按 CUDA 12/13 提供 extras

## 适用场景

- MoE 训练中加速 expert 并行 token shuffle
- 训练与推理进程组之间做权重 rollout 的张量重分片
- 分布式训练中需要通信容错避免挂起的场景

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: NCCL Extensions is a repository of communication patterns for AI use cases,
> L4: built on top of NCCL device and host APIs. It speeds up tensor communication
> L5: for workloads like MoE token shuffle and reinforcement learning weight rollout.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nccl-extensions 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 82 --> 94
    line [83, 84, 85, 86, 87, 90, 91, 93]
```

2026-11-23 83 → 2026-12-22 93（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9b466c3eabac` · [字段定义](../../DATASET.md)*
