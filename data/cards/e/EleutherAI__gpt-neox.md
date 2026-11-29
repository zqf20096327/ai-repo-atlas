# EleutherAI/gpt-neox

⭐ 7,474 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/EleutherAI/gpt-neox) · [官网](https://www.eleuther.ai/) · 组织维护

**在 GPU 上训练大规模自回归语言模型的开源库**

EleutherAI 的大规模语言模型训练库，基于 NVIDIA Megatron 并融合 DeepSpeed 技术与自研优化。提供 ZeRO 与 3D 并行分布式训练、旋转/alibi 位置编码、并行前馈注意力等特性，内置 Pythia/PaLM/Falcon/LLaMA 等预置配置。支持 Slurm、MPI、pdsh 等多种多节点启动方式，可运行于 NVIDIA 与 AMD GPU。README 明确说明该库面向从零训练数十亿参数模型，通用推理建议使用 Hugging Face transformers。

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

- ZeRO 与 3D 并行的大规模分布式训练
- 预置 Pythia、PaLM、Falcon、LLaMA 1/2 等架构配置
- 支持 Slurm/MPI/pdsh/IBM JSM 多节点启动
- 支持 AMD（MI100/MI250X）与 NVIDIA GPU 的 JIT 融合内核

## 适用场景

- 从零预训练数十亿参数的自回归语言模型
- 在多节点 GPU 集群上运行大规模训练作业
- 复现 Pythia、StableLM 等已发布模型的训练配置

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: This repository records EleutherAI's library for training large-scale language models on GPUs. Our current framework
> L15: * Distributed training with ZeRO and 3D parallelism
> L16: * A wide variety of systems and hardwares, including launching via Slurm, MPI, and the IBM Job Step Manager, and ha

## 星数曲线

```mermaid
xychart-beta
    title "EleutherAI/gpt-neox 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 7467 --> 7477
    line [7470, 7469, 7468, 7469, 7471, 7472, 7473, 7476, 7475, 7474, 7475, 7476, 7474, 7474]
```

2026-10-27 7,470 → 2026-11-29 7,474（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e29f9c9f86e3` · [字段定义](../../DATASET.md)*
