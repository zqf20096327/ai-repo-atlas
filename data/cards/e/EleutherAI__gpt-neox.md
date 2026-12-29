# EleutherAI/gpt-neox

⭐ 7,484 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/EleutherAI/gpt-neox) · [官网](https://www.eleuther.ai/) · 组织维护

**供研究者在 GPU 上从零训练大规模自回归语言模型的库**

EleutherAI 维护的大规模语言模型训练库，基于 NVIDIA Megatron 并吸收 DeepSpeed 技术。提供 ZeRO 与 3D 并行分布式训练、rotary/alibi 位置编码与 flash attention 等架构特性、Pythia/PaLM/Falcon/LLaMA 等预置配置，支持 Slurm/MPI/IBM JSM 多节点启动，可在 NVIDIA 与 AMD GPU 上运行。README 明确说明其定位是从零训练数十亿参数模型，通用推理建议改用 Hugging Face transformers。安装提供 pip 依赖清单与 Docker/Apptainer 容器方案。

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
- 支持 Slurm、MPI、IBM Job Step Manager 多节点启动
- 预置 Pythia、PaLM、Falcon、LLaMA 1/2 等架构配置
- 支持 NVIDIA 与 AMD GPU（MI100/MI250X）JIT 融合内核

## 适用场景

- 从零预训练数十亿参数的自回归语言模型
- 在 Slurm/MPI 集群上编排多节点训练任务
- 基于 Pythia/LLaMA 等预置配置复现训练实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: This repository records EleutherAI's library for training large-scale language models on GPUs. Our current framework
> L10: **If you are not looking to train models with billions of parameters from scratch, this is likely the wrong library

## 星数曲线

```mermaid
xychart-beta
    title "EleutherAI/gpt-neox 星数(近 17 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 7471 --> 7485
    line [7474, 7475, 7476, 7475, 7474, 7475, 7472, 7473, 7475, 7476, 7477, 7478, 7479, 7482, 7483, 7484, 7484]
```

2026-11-30 7,474 → 2026-12-29 7,484（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `be2972367b3a` · [字段定义](../../DATASET.md)*
