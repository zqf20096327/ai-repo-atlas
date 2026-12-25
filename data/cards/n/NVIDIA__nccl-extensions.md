# NVIDIA/nccl-extensions

⭐ 94 · Cuda · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/NVIDIA/nccl-extensions) · 组织维护

**基于 NCCL 的 AI 通信模式扩展库：加速 MoE 与 RL 通信**

NVIDIA 维护的通信模式仓库，构建于 NCCL 设备与主机 API 之上，包含四个子项目：MoE token 路由的专家并行 Dispatch/Combine 原语、训练与推理进程组之间零拷贝 tensor 重分片的 Mesh-to-Mesh、N 维集合通信、以及对等故障时不挂起的容错集合通信（含 torch.distributed 后端）。提供 Python 绑定，PyPI 预编译 wheel 支持按 CUDA 大版本选择 extra；亦可从源码用 Make 构建，源码构建需要匹配的 CUDA toolkit（含 nvcc）与 NCCL 2.31+/2.32+ 头文件。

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

- MoE 专家并行的 Dispatch/Combine 设备函数，可与计算融合
- Mesh-to-Mesh 单次零拷贝 tensor 重分片
- 容错集合通信：peer 失败时返回贡献 rank 集而非挂起
- Python 绑定与按 CUDA 版本选择的 PyPI wheel

## 适用场景

- MoE 训练中加速 token shuffle 通信
- 强化学习 rollout 中在训练与推理 rank 间重分片权重
- 需要容错集合通信的分布式训练任务

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: NCCL Extensions is a repository of communication patterns for AI use cases,
> L4: built on top of NCCL device and host APIs. It speeds up tensor communication
> L40: Python package (`nccl-extensions`) providing Pythonic wrappers for `nccl_ep`

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nccl-extensions 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 82 --> 95
    line [83, 84, 85, 86, 87, 90, 91, 93, 94, 94]
```

2026-11-26 83 → 2026-12-25 94（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5df96bd4c531` · [字段定义](../../DATASET.md)*
