# NVIDIA-NeMo/Automodel

⭐ 1,152 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA-NeMo/Automodel) · [官网](https://docs.nvidia.com/nemo/automodel/nightly) · 组织维护

**面向开发者的 LLM/VLM PyTorch 分布式微调训练库**

NeMo AutoModel 是基于 PyTorch 分布式原生的训练库，用于大语言模型与视觉语言模型的微调，提供对 Hugging Face 模型的开箱即用支持。核心机制包括 FSDP2、专家并行（EP）、流水线并行（PP）、上下文并行（CP）、packed sequence 训练，以及 SFT/LoRA/全参数微调配方（recipes）；News 部分按时间列出对各厂商 MoE/稠密/VLM/文生图模型的适配记录，并提供投机采样 drafter 训练与 RL 训练-推理一致性相关实现。面向需要在大规模 GPU 集群上微调大模型的开发者。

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

- PyTorch 分布式原生训练，支持 FSDP2/EP/PP/CP 并行策略
- 对 Hugging Face 模型开箱即用，按 News 列出大量模型适配记录
- 提供 SFT、LoRA、全参数微调与 128K/256K packed 长序列配方
- 支持 EAGLE/DFlash 等投机采样 drafter 的端到端训练

## 适用场景

- 在 H100/GB200 集群上对开源 MoE 大模型做全参数微调
- 用 LoRA 配方微调视觉语言模型或文生图模型
- 为特定下游任务准备 SFT/预训练训练配方

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L9: 📖 Documentation • 🔥 Ready-to-Use Recipes • 💡 Examples • Model Coverage • Performance • 🤝 Contributing
> L19: - [11/04/2026]**REINFORCE-Zero** We added a train-inference consistency skill: the trainer calls the rollout engine
> L49: - [07/29/2026]**Kimi K3** We now support full-parameter fine-tuning for Moonshot AI's 2.8T-parameter MoE model on N

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Automodel 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1074 --> 1159
    line [1081, 1082, 1083, 1084, 1087, 1092, 1096, 1097, 1099, 1100, 1102, 1103, 1105, 1109, 1110, 1115, 1123, 1128, 1133, 1137, 1141, 1152, 1152]
```

2026-11-12 1,081 → 2026-12-11 1,152（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ce9e0f0623ca` · [字段定义](../../DATASET.md)*
