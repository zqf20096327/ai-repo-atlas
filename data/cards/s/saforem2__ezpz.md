# saforem2/ezpz

⭐ 43 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/saforem2/ezpz) · [官网](http://ezpz.cool/) · 个人维护

**面向 PyTorch 开发者的可移植分布式训练启动库**

为 PyTorch 分布式训练提供跨硬件可移植的启动层：自动检测设备（NVIDIA/AMD/Intel/MPS/CPU）并选择对应后端（CUDA/NCCL、XPU/CCL、MPS、CPU/Gloo），同一脚本可在笔记本到千节点超算上以相同命令启动。原生集成 PBS 与 SLURM 调度器，自动发现 hostfile 并分配 rank；内置 History 类记录、绘图与保存训练指标；提供 launch/test/benchmark/doctor 等 CLI 做作业启动、冒烟测试与环境诊断。以 Python 包发布，文档位于 ezpz.cool。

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
- 原生 PBS 与 SLURM 支持，自动 hostfile 发现与 rank 分配
- CLI 工具：ezpz launch/submit/test/benchmark/doctor
- 内置 History 类记录、绘制并保存训练指标

## 适用场景

- 同一训练脚本在 Mac 笔记本、单 GPU 与超算集群间迁移
- 在 SLURM/PBS 集群上提交分布式 PyTorch 训练作业
- 诊断分布式环境中的 NCCL/CCL 等报错与调度器问题

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: `ezpz` makes distributed PyTorch launches portable across any supported
> L18: - **CLI tools** — `ezpz launch`, `ezpz test`, `ezpz doctor` for launching

## 星数曲线

```mermaid
xychart-beta
    title "saforem2/ezpz 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-14", "2026-11-26", "2026-12-09"]
    y-axis "stars" 42 --> 45
    line [43, 44, 43, 43]
```

2026-11-10 43 → 2026-12-09 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `773827daf79b` · [字段定义](../../DATASET.md)*
