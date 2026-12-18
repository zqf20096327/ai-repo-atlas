# NVIDIA-NeMo/Automodel

⭐ 1,165 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA-NeMo/Automodel) · [官网](https://docs.nvidia.com/nemo/automodel/nightly) · 组织维护

**基于 PyTorch 分布式的 LLM/VLM 微调训练库，原生支持 Hugging Face 模型**

NVIDIA 维护的 PyTorch 原生分布式训练库，面向 LLM 与 VLM 的微调场景：支持全参数 SFT、LoRA/PEFT、预训练、128K 长上下文打包序列、专家并行（EP）、流水线并行（PP）、上下文并行（CP）与 FSDP2，并提供 SFT/LoRA recipe、模型覆盖页与评估教程；包含 speculative decoding drafter 训练与 REINFORCE-Zero 类 RL 训练一致性支持。面向需要微调大模型的开发者与科研人员。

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

- 支持 SFT、LoRA、全参数微调与预训练 recipe
- 支持专家/流水线/上下文并行与 FSDP2、打包长上下文序列
- 支持 EAGLE/DFlash 等 speculative decoding drafter 端到端训练
- 覆盖文本、视觉语言、图像生成与全模态（文本·图像·音频）模型

## 适用场景

- 在自己数据上微调 LLM/VLM（SFT 或 LoRA）
- 多节点 GPU 集群上做大规模 MoE 模型微调
- 长上下文（128K/256K）打包序列训练
- 训练 speculative decoding 的 drafter 模型

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: 📖 Documentation • 🔥 Ready-to-Use Recipes • 💡 Examples • Model Coverage • Performance • 🤝 Contributing
> L19: - [11/04/2026]**REINFORCE-Zero** We added a train-inference consistency skill: the trainer calls the rollout engine

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Automodel 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1080 --> 1172
    line [1087, 1092, 1096, 1097, 1099, 1100, 1102, 1103, 1105, 1109, 1110, 1115, 1123, 1128, 1133, 1137, 1141, 1152, 1154, 1156, 1159, 1160, 1165]
```

2026-11-19 1,087 → 2026-12-18 1,165（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7aa95ec37d1d` · [字段定义](../../DATASET.md)*
