# NVIDIA-NeMo/Automodel

⭐ 1,167 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA-NeMo/Automodel) · [官网](https://docs.nvidia.com/nemo/automodel/nightly) · 组织维护

**LLM/VLM 的 PyTorch 分布式微调训练库**

NeMo AutoModel 是面向 LLM 与 VLM 的 PyTorch 分布式训练库，宣称原生分布式并提供对 Hugging Face 模型的开箱即用支持。README 的 News 区持续记录新增模型的微调支持：覆盖稠密与 MoE 架构的 SFT、LoRA/PEFT、文本生成与文生图模型，以及专家/流水线/上下文并行、128K 打包长序列、推测解码 drafter 训练（EAGLE/DFlash）等能力，每条记录附对应 recipe 与模型覆盖页。Python 3.11+，项目由 NVIDIA 维护并接受社区贡献。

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

- 支持稠密与 MoE 模型的 SFT 与 LoRA 微调
- 提供专家并行、流水线并行、上下文并行（FSDP2）
- 支持 128K/256K 打包长序列训练
- 支持推测解码 drafter 的端到端训练与导出

## 适用场景

- 在自己准备的模型上做全参数或 LoRA 微调
- 按官方 recipe 在多 GPU/多节点上跑长上下文打包训练
- 为 RL 训练保持训练与推理 logprob 一致（REINFORCE-Zero 场景）

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L1: # 🚀 NeMo AutoModel
> L9: 📖 Documentation • 🔥 Ready-to-Use Recipes • 💡 Examples • Model Coverage • Performance • 🤝 Contributing

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Automodel 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1085 --> 1174
    line [1092, 1096, 1097, 1099, 1100, 1102, 1103, 1105, 1109, 1110, 1115, 1123, 1128, 1133, 1137, 1141, 1152, 1154, 1156, 1159, 1160, 1165, 1167]
```

2026-11-20 1,092 → 2026-12-19 1,167（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `551b161d8ae5` · [字段定义](../../DATASET.md)*
