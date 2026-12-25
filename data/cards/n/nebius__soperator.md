# nebius/soperator

⭐ 485 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/nebius/soperator) · 组织维护

**在 Kubernetes 上运行 Slurm 集群的运维团队工具**

Soperator 是一个 Kubernetes operator，将 SlurmCluster 自定义资源调和为可用的 Slurm 集群，包含控制器、登录节点、CUDA/NCCL 栈、共享存储、健康检查与记账。面向需要提供 Slurm 而不想逐部件手工管理的平台团队，以及从裸金属迁移到 Kubernetes 的团队。机制上采用共享根文件系统（jail）保持节点一致，通过主动/被动健康检查自动排水与替换故障节点，并提供临时节点与 InfiniBand 感知调度。限制包括单分区与 GPU-only/CPU-only 集群约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 SlurmCluster CR 声明并自动调和整个 Slurm 集群
- 被动与主动健康检查自动排水并替换故障节点
- 共享根文件系统（jail）消除节点间配置漂移
- 临时节点按需伸缩与 InfiniBand 拓扑感知放置

## 适用场景

- 在自有 Kubernetes 集群上部署 AI 训练/HPC 用的 Slurm
- 从裸金属 Slurm 迁移到 Kubernetes 化管理
- 减少坏 GPU 节点对长训练任务的中断
- 提升集群 GPU 利用率与作业调度效率

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Soperator is an open-source Kubernetes operator for running Slurm clusters for AI training and high-performance comp
> L24: Slurm is a common scheduler for AI training and HPC workloads. Soperator is a Kubernetes operator that turns a `Slu
> L26: It is intended for platform teams and engineers who need to provide Slurm without managing each part of the cluster

## 星数曲线

```mermaid
xychart-beta
    title "nebius/soperator 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 468 --> 486
    line [469, 471, 472, 473, 474, 475, 477, 478, 479, 484, 485, 485]
```

2026-11-26 469 → 2026-12-25 485（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbab3da95100` · [字段定义](../../DATASET.md)*
