# NVIDIA/nccl-extensions

⭐ 87 · Cuda · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/nccl-extensions) · 组织维护

**为 AI 训练工作负载提供基于 NCCL 的通信原语库**

NVIDIA 维护的基于 NCCL 设备与主机 API 的通信模式仓库，面向 AI 场景加速张量通信：MoE token 路由的 Expert Parallelism 原语（nccl_ep）、两组 GPU 进程间零拷贝张量重分片（nccl_m2n）、N 维集合通信（nccl_nd）以及在节点失效时保持进展的容错集合通信并附带 torch.distributed 后端（nccl_ft）。提供 Python 绑定包 nccl-extensions，支持 PyPI 预编译 wheel 与源码 make 构建，运行需匹配 CUDA 主版本的 toolkit 与 NCCL 2.32.3+。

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

- MoE token 路由的 dispatch/combine 原语，基于 NCCL Device API
- mesh-to-mesh 单次零拷贝张量重分片（训练/推理进程组之间）
- 容错集合通信：timeout、active-rank mask，节点失败不挂起
- 提供 nccl.ep / nccl.m2n Python 绑定与 ft_nccl torch 后端

## 适用场景

- MoE 训练中的 token shuffle 通信加速
- 训练与推理进程组之间的张量重分片（rollout）
- 大规模分布式训练中需要容错集合通信的场景

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: NCCL Extensions is a repository of communication patterns for AI use cases,
> L4: built on top of NCCL device and host APIs. It speeds up tensor communication
> L39: ### `python/` — Python bindings

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nccl-extensions 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-30", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 81 --> 88
    line [82, 83, 84, 85, 86, 87, 87]
```

2026-11-18 82 → 2026-12-17 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5f1319bf0fac` · [字段定义](../../DATASET.md)*
