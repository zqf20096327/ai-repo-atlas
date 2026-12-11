# pytorch/torchtitan

⭐ 6,074 · Python · BSD-3-Clause · 推送 2026-12-10 · [GitHub](https://github.com/pytorch/torchtitan) · 组织维护

**供研究者用 PyTorch 原生方案大规模预训练与后训练生成式 AI 模型**

PyTorch 官方的原生大规模训练平台，以单一可读代码库覆盖预训练、SFT 到强化学习（TitanRL）。核心机制是通过 DeviceMesh/DTensor 将 FSDP2、张量、流水线、上下文、专家并行组合成 N-D 布局，无需改写模型；训练与 vLLM 生成共享同一模型定义，支持 batch-invariant 位级可复现模式。安装需 PyTorch nightly（Python 3.11+），稳定版发布于 PyPI/conda-forge，支持 Slurm 多节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 可组合并行：FSDP2/TP/PP/CP/EP 经 DeviceMesh 与 DTensor 叠加为 N-D 布局
- 预训练到 RL 一套栈：TitanRL 复用模型定义与 kernel，trainer 与 vLLM 共享
- 支持 MXFP8/NVFP4 低精度、Dist-MoE、CUDA graphs 等技术
- 报告最高 512 GPU 规模的性能并验证收敛

## 适用场景

- 在多 GPU/多节点集群上预训练 Llama、Qwen、DeepSeek 等开源模型
- 对 chat 数据做 SFT 或 LoRA 微调
- 用 GRPO/DAPO 损失运行 RL 后训练流程
- 研究并行策略组合与训练数值可复现性

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: `torchtitan` is a clean-room, PyTorch-native implementation of large-scale
> L16: supervised fine-tuning to reinforcement learning, composing FSDP, tensor,
> L23: - **Pretraining to RL in one stack.** TitanRL runs the

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/torchtitan 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5881 --> 6091
    line [5898, 5903, 5907, 5910, 5914, 5919, 5926, 5927, 5932, 5938, 5950, 5966, 5979, 5989, 5999, 6003, 6006, 6018, 6039, 6047, 6058, 6061, 6063, 6068, 6074, 6074]
```

2026-11-12 5,898 → 2026-12-11 6,074（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0a23dc2b327e` · [字段定义](../../DATASET.md)*
