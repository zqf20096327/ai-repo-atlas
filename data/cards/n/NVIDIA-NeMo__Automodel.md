# NVIDIA-NeMo/Automodel

⭐ 1,123 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/NVIDIA-NeMo/Automodel) · [官网](https://docs.nvidia.com/nemo/automodel/nightly) · 组织维护

**面向 LLM/VLM 微调开发者的 PyTorch 分布式训练库**

NeMo AutoModel 是 NVIDIA 维护的 PyTorch 原生分布式训练库，面向大语言模型与视觉语言模型的微调。基于 FSDP2 提供专家并行、流水线并行、上下文并行等并行策略，支持全参数 SFT 与 LoRA，并宣称开箱支持 Hugging Face 模型。README 以 News 形式持续记录新增模型覆盖（密集、MoE、VLM、文生图模型）与打包序列、投机解码训练等功能，配套 recipe、文档与模型覆盖页。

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

- 支持 SFT、LoRA 与全参数微调，含 128K/256K 长上下文打包序列 recipe
- 提供 FSDP2、专家并行、流水线并行、上下文并行等分布式并行方式
- 覆盖密集、MoE、视觉语言、文生图等多类 Hugging Face 模型
- 支持 EAGLE/DFlash 等投机解码 drafter 的端到端训练

## 适用场景

- 在多 GPU/多节点上微调开源 LLM 或 VLM
- 为 MoE 大模型选择专家/流水线/上下文并行策略做 SFT 或 LoRA
- 训练投机解码 drafter 并导出到推理布局
- 查找特定开源模型的现成微调 recipe

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L1: # 🚀 NeMo AutoModel
> L9: 📖 Documentation • 🔥 Ready-to-Use Recipes • 💡 Examples • Model Coverage • Performance • 🤝 Contributing
> L41: - [08/14/2026]**Qwen3.8-27B** We now support full-parameter SFT and LoRA fine-tuning for Qwen's dense 27B vision-la

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Automodel 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1040 --> 1130
    line [1064, 1047, 1079, 1080, 1082, 1081, 1082, 1083, 1084, 1087, 1092, 1096, 1097, 1099, 1100, 1102, 1103, 1105, 1109, 1110, 1115, 1123]
```

2026-11-01 1,064 → 2026-12-04 1,123（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8fa7572ce338` · [字段定义](../../DATASET.md)*
