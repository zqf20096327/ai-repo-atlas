# NVIDIA/nccl-extensions

⭐ 85 · Cuda · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/NVIDIA/nccl-extensions) · 组织维护

**基于 NCCL 的 AI 通信模式库：加速 MoE 与 RL 张量通信**

NVIDIA 维护的通信模式仓库，构建于 NCCL 设备与主机 API 之上，含三个子库：MoE token 路由的 dispatch/combine 原语（nccl_ep）、两组 GPU 进程间单次零拷贝张量重分片的实验库（nccl_m2n）、N 维张量实验集合通信（nccl_nd），并提供 Python 绑定包 nccl-extensions。面向分布式训练/推理开发者。可按 CUDA 大版本安装预编译 wheel，也可源码构建；运行需匹配的 CUDA 工具链（含 nvcc）与 NCCL ≥ 2.32.3，旧版 NCCL 在启动时被拒绝。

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

- nccl_ep：MoE token 路由的 dispatch/combine 通信原语（Device API，LSA/GIN 操作）
- nccl_m2n：trainer 与 inference 进程组之间单次零拷贝张量重分片
- Python 包提供 nccl.ep / nccl.m2n 包装，支持 CUDA 12/13 extras
- 支持 x86-64 与 aarch64、CPython 3.10–3.14 的预编译 wheel

## 适用场景

- 加速 MoE 训练中的 token shuffle 通信
- 训练与推理进程组之间高效重分片张量
- 分布式 RL 权重 rollout 场景的通信加速

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: NCCL Extensions is a repository of communication patterns for AI use cases,
> L14: Optimized dispatch and combine primitives for Mixture-of-Experts (MoE) token
> L26: Python package (`nccl-extensions`) providing Pythonic wrappers for `nccl_ep`

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nccl-extensions 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-30", "2026-12-05", "2026-12-06"]
    y-axis "stars" 69 --> 86
    line [73, 70, 76, 77, 78, 79, 80, 82, 83, 84, 85, 85]
```

2026-11-02 73 → 2026-12-06 85（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `43bb72ac1a21` · [字段定义](../../DATASET.md)*
