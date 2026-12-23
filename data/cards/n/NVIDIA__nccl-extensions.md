# NVIDIA/nccl-extensions

⭐ 94 · Cuda · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA/nccl-extensions) · 组织维护

**面向 AI 工作负载的 NCCL 通信模式扩展库**

NVIDIA 维护的 NCCL 扩展仓库，基于 NCCL Device/Host API 提供 AI 场景的通信原语：MoE token 路由的 dispatch/combine（nccl_ep）、两组 GPU 进程间零拷贝张量重分片（nccl_m2n）、N 维集合通信（nccl_nd）与容错集合通信（nccl_ft，含超时与活跃秩掩码、成员收缩/重加入、torch.distributed 后端）。提供 Python 包 nccl-extensions，PyPI 有 Linux x86-64/aarch64 预编译 wheel，也可从源码用 make 构建；CUDA 版本与 NCCL 版本有对应要求。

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

- nccl_ep 提供 MoE token 路由的 dispatch/combine 原语
- nccl_m2n 支持两组 GPU 进程间单次零拷贝张量重分片
- nccl_ft 集合通信在节点故障时返回贡献秩集合而非挂起
- 提供 Python 绑定包 nccl-extensions，按 CUDA 大版本提供 extras

## 适用场景

- MoE 训练中的 token shuffle 通信加速
- 训练与推理进程组之间的权重 rollout/重分片
- 需要容错集合通信的分布式训练任务

## 场景标签

 · 领域:AI 基础设施/分布式通信

## 证据(README 行号)

> L3: NCCL Extensions is a repository of communication patterns for AI use cases,
> L4: built on top of NCCL device and host APIs. It speeds up tensor communication
> L33: Python package (`nccl-extensions`) providing Pythonic wrappers for `nccl_ep`

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nccl-extensions 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 82 --> 95
    line [83, 84, 85, 86, 87, 90, 91, 93, 94]
```

2026-11-24 83 → 2026-12-23 94（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e54451b0d865` · [字段定义](../../DATASET.md)*
