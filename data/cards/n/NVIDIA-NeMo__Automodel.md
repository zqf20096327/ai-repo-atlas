# NVIDIA-NeMo/Automodel

⭐ 1,137 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/NVIDIA-NeMo/Automodel) · [官网](https://docs.nvidia.com/nemo/automodel/nightly) · 组织维护

**LLM/VLM 分布式微调训练库，面向开源模型训练者**

NeMo AutoModel 是 NVIDIA 维护的 PyTorch 原生分布式训练库，用于大语言模型与视觉语言模型的微调（SFT、LoRA、预训练、RL）。关键机制包括 FSDP2、专家/流水线/上下文并行、打包长序列训练、投机解码 drafter 训练，以及与 vLLM 的训练-推理一致性对齐。提供即用型 recipe（覆盖密集与 MoE 模型）与 Hugging Face 模型直接加载，文档与 CI/CD 齐备，需要 Python 3.11+ 与 NVIDIA GPU 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SFT、LoRA、预训练与 REINFORCE-Zero 异步 RL 微调
- FSDP2 与专家/流水线/上下文并行及 128K 打包序列训练
- 覆盖 Hugging Face 模型生态的即用 recipe 与模型覆盖页
- 支持 EAGLE/DFlash 等投机解码 drafter 端到端训练

## 适用场景

- 在多节点 GPU 集群上对开源 LLM/VLM 做全参数或 LoRA 微调
- 为 MoE 大模型（EP/PP/CP）搭建长上下文训练流程
- 为本地/边缘助手微调小型模型
- 训练投机解码 drafter 并导出到推理布局

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: # 🚀 NeMo AutoModel
> L19: - [11/04/2026]**REINFORCE-Zero** We added a train-inference consistency skill: the trainer calls the rollout engine

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Automodel 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1038 --> 1146
    line [1047, 1079, 1080, 1082, 1081, 1082, 1083, 1084, 1087, 1092, 1096, 1097, 1099, 1100, 1102, 1103, 1105, 1109, 1110, 1115, 1123, 1128, 1133, 1137]
```

2026-11-07 1,047 → 2026-12-07 1,137（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a270ef125b78` · [字段定义](../../DATASET.md)*
