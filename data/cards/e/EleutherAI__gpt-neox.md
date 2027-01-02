# EleutherAI/gpt-neox

⭐ 7,488 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/EleutherAI/gpt-neox) · [官网](https://www.eleuther.ai/) · 组织维护

**在 GPU 上训练大规模自回归语言模型的框架**

EleutherAI 的大规模语言模型训练库，基于 NVIDIA Megatron 并融合 DeepSpeed 技术：支持 ZeRO 与 3D 并行分布式训练、rotary/alibi 位置编码、flash attention 等架构，预置 Pythia/PaLM/Falcon/LLaMA 等架构配置，可经 Slurm、MPI、IBM Job Step Manager 启动，并在 NVIDIA/AMD GPU 及多个超算集群上运行。定位为从零训练数十亿参数模型的工具，官方声明通用推理需求应改用 Hugging Face transformers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ZeRO 与 3D 并行分布式训练
- 支持 Slurm/MPI/IBM JSM 多节点启动与 pdsh 默认 launcher
- 预置 Pythia、PaLM、Falcon、LLaMA 1&2 架构配置
- 支持 AMD GPU（MI100/MI250X）JIT 融合内核编译

## 适用场景

- 从零预训练数十亿参数的自回归语言模型
- 在 Slurm/MPI 集群上编排多节点训练作业
- 使用 Docker/Apptainer 容器运行训练环境

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: This repository records EleutherAI's library for training large-scale language models on GPUs. Our current framework
> L10: **If you are not looking to train models with billions of parameters from scratch, this is likely the wrong library
> L15: * Distributed training with ZeRO and 3D parallelism

## 星数曲线

```mermaid
xychart-beta
    title "EleutherAI/gpt-neox 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 7471 --> 7488
    line [7474, 7475, 7476, 7475, 7474, 7475, 7472, 7473, 7475, 7476, 7477, 7478, 7479, 7482, 7483, 7484, 7487, 7487]
```

2026-12-03 7,474 → 2027-01-02 7,487（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `82830cd97051` · [字段定义](../../DATASET.md)*
