# NVIDIA-NeMo/Automodel

⭐ 1,177 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/NVIDIA-NeMo/Automodel) · [官网](https://docs.nvidia.com/nemo/automodel/nightly) · 组织维护

**面向 LLM/VLM 的 PyTorch 原生分布式微调训练库**

NVIDIA 维护的 PyTorch 分布式原生训练库，对 Hugging Face 模型提供开箱即用支持：读取 HF checkpoint 后，以 FSDP2 为基础组合专家并行、流水线并行、上下文并行与打包长序列训练，支持全参数 SFT 与 LoRA 两条微调路径，并附带文本到图像模型的 LoRA 微调与 speculative decoding drafter 训练能力。以 News 形式滚动发布新覆盖模型（MoE、VLM、混合注意力等）的配方与模型覆盖页。定位为供开发者在多 GPU 环境接入与运行微调任务的训练框架。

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

- 基于 FSDP2 的专家/流水线/上下文并行组合训练
- 支持 SFT 与 LoRA 两种微调路径及 128K 打包长序列配方
- 覆盖 MoE、VLM、混合注意力等多类 HF 模型
- 提供训练-推理一致性技能，logprobs 与 vLLM 逐位一致

## 适用场景

- 在多 GPU/多节点环境对 HF 上的 LLM 或 VLM 做全参数或 LoRA 微调
- 为 MoE 模型配置专家并行与上下文并行的长上下文训练
- 训练 EAGLE/DFlash 等投机解码 drafter 并导出为服务布局

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L9: 📖 Documentation • 🔥 Ready-to-Use Recipes • 💡 Examples • Model Coverage • Performance • 🤝 Contributing
> L21: - [11/04/2026]**REINFORCE-Zero** We added a train-inference consistency skill: the trainer calls the rollout engine

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Automodel 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1093 --> 1184
    line [1100, 1102, 1103, 1105, 1109, 1110, 1115, 1123, 1128, 1133, 1137, 1141, 1152, 1154, 1156, 1159, 1160, 1165, 1167, 1169, 1171, 1172, 1174, 1177]
```

2026-11-25 1,100 → 2026-12-24 1,177（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `467a6641dab3` · [字段定义](../../DATASET.md)*
