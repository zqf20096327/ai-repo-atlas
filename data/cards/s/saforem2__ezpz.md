# saforem2/ezpz

⭐ 43 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/saforem2/ezpz) · [官网](http://ezpz.cool/) · 个人维护

**面向 PyTorch 用户的跨硬件分布式训练启动器**

ezpz 提供 `ezpz launch` 等 CLI 工具，自动检测设备（NVIDIA/AMD/Intel/MPS/CPU）与调度器（PBS/SLURM/mpirun），使同一训练脚本在不同硬件上以零代码改动启动分布式运行。附带作业提交、状态查询、队列监控、诊断（doctor/fix）、基准测试与指标记录等配套命令，面向在单机与 HPC 集群间迁移分布式训练的开发者与科研用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动设备检测与后端选择（CUDA/NCCL、XPU/CCL、MPS、CPU/Gloo）
- 原生 PBS/SLURM 支持，自动 hostfile 发现与 rank 分配
- 内置 History 类记录、绘制与保存训练指标
- 覆盖作业提交、监控、诊断、基准测试的完整 CLI 命令集

## 适用场景

- 在笔记本电脑、单 GPU 与超算节点上用同一命令启动分布式训练
- 向 PBS/SLURM 队列批量提交并监控训练作业
- 诊断集群环境的启动问题并应用修复
- 在多台 ALCF 机器上运行基准测试并收集结果

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: `ezpz` makes distributed PyTorch launches portable across any supported
> L14: - **HPC integration** — native PBS and SLURM support with automatic hostfile
> L57: |`ezpz launch`|launch a command across the detected scheduler (PBS/Slurm/mpirun)|

## 星数曲线

```mermaid
xychart-beta
    title "saforem2/ezpz 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 42 --> 45
    line [44, 43, 43]
```

2026-11-24 44 → 2026-12-23 43（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0faebb3fa20f` · [字段定义](../../DATASET.md)*
