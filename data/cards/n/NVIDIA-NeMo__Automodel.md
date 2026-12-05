# NVIDIA-NeMo/Automodel

⭐ 1,128 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/NVIDIA-NeMo/Automodel) · [官网](https://docs.nvidia.com/nemo/automodel/nightly) · 组织维护

**面向 LLM/VLM 的 PyTorch 分布式原生微调训练库**

NeMo AutoModel 是 NVIDIA 维护的基于 PyTorch 分布式原生的训练库，用于对大语言模型与视觉语言模型进行 SFT、LoRA、全参数微调与预训练，内置对 Hugging Face 模型格式的直接支持。提供现成 recipes（SFT/LoRA/打包长上下文/预训练），支持 FSDP2、专家并行、流水线并行、上下文并行等并行策略，并覆盖 FP8/NVFP4/MXFP8 checkpoint 加载、推测解码 drafter 训练与训练-推理一致性（vLLM kernel 对齐）等机制。安装方式包括 pip 与 docker。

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

- 原生 PyTorch 分布式训练，支持 FSDP2/专家/流水线/上下文并行
- 对 Hugging Face 模型开箱即用，覆盖大量稠密与 MoE、VLM 模型
- 提供 SFT、LoRA、128K/256K packed 长上下文与预训练 recipes
- 训练-推理一致性：logprobs 与 vLLM 逐位一致，支持推测解码 drafter 训练

## 适用场景

- 对 Hugging Face 上的 LLM/VLM 做 SFT 或 LoRA 微调
- 在多节点 GPU 上对 MoE 大模型做全参数训练
- 训练 EAGLE/DFlash 等推测解码 drafter 并导出到推理布局

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: # 🚀 NeMo AutoModel
> L18: - [11/04/2026]**REINFORCE-Zero** We added a train-inference consistency skill: the trainer calls the rollout engine

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Automodel 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1039 --> 1136
    line [1064, 1047, 1079, 1080, 1082, 1081, 1082, 1083, 1084, 1087, 1092, 1096, 1097, 1099, 1100, 1102, 1103, 1105, 1109, 1110, 1115, 1123, 1128]
```

2026-11-02 1,064 → 2026-12-05 1,128（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2bc6b9448f5a` · [字段定义](../../DATASET.md)*
