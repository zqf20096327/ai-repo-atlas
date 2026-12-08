# pytorch/torchtitan

⭐ 6,063 · Python · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/pytorch/torchtitan) · 组织维护

**给研究者的生成式 AI 模型大规模预训练/后训练 PyTorch 平台**

PyTorch 原生的大规模训练代码库，覆盖预训练、监督微调到强化学习（TitanRL）。核心机制是通过 DeviceMesh 与 DTensor 将 FSDP2、张量、流水线、上下文、专家并行组合成 N-D 布局；训练以 Python recipe 形式配置，每个 run 是可读可改的函数。支持 MXFP8/NVFP4 低精度、分布式检查点、Hugging Face safetensors 读写、TensorBoard/W&B 指标与调试工具，并提供 Slurm 多节点训练脚本。需要 PyTorch nightly 与 GPU 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FSDP2/TP/PP/CP/EP 通过 DeviceMesh 与 DTensor 组合为 N-D 并行
- 训练与 vLLM 生成共用模型定义，支持 bitwise 可复现的 batch-invariant 模式
- 支持 Llama、Qwen、DeepSeek、Kimi、gpt-oss、FLUX 等模型及 LoRA、Dist-MoE、CUDA graphs
- 分布式检查点、HF safetensors 转换、Slurm 多节点脚本与调试工具链

## 适用场景

- 在多 GPU/多节点上预训练大语言模型并组合多种并行策略
- 对 Llama/Qwen 等模型做 SFT 或 LoRA 微调
- 用 TitanRL 跑 GRPO/DAPO 等强化学习后训练
- 在单 GPU 上用 fake-backend 干跑大规模并行布局

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: `torchtitan` is a clean-room, PyTorch-native implementation of large-scale
> L23: - **Pretraining to RL in one stack.** TitanRL runs the
> L172: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/torchtitan 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5869 --> 6080
    line [5886, 5891, 5895, 5898, 5903, 5907, 5910, 5914, 5919, 5926, 5927, 5932, 5938, 5950, 5966, 5979, 5989, 5999, 6003, 6006, 6018, 6039, 6047, 6058, 6061, 6063, 6063]
```

2026-11-08 5,886 → 2026-12-08 6,063（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8559e9c76592` · [字段定义](../../DATASET.md)*
