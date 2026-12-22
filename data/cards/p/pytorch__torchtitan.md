# pytorch/torchtitan

⭐ 6,109 · Python · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/pytorch/torchtitan) · 组织维护

**PyTorch 原生的大规模生成式 AI 模型训练平台**

torchtitan 是 PyTorch 官方维护的大规模训练代码库，覆盖从预训练到监督微调再到强化学习的完整流程。核心机制是可组合并行：模型声明分片方式后，FSDP2、张量并行、流水线并行、上下文并行与专家并行通过 DeviceMesh 与 DTensor 组合为 N-D 布局。训练以 Python recipe 形式配置，通过 module/config 选择；TitanRL 在训练器与 vLLM 生成端复用同一模型定义，支持批不变模式。需 PyTorch nightly，建议从源码安装。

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

- FSDP2/TP/PP/CP/EP 通过 DeviceMesh 与 DTensor 组合为 N-D 并行布局
- 预训练、SFT、LoRA 与 TitanRL 强化学习在同一代码栈内
- 支持 MXFP8/NVFP4 低精度训练、分布式 checkpointing 与异步保存
- 内置 TensorBoard/W&B 指标、性能剖析与 Fake-backend 单卡干跑

## 适用场景

- 在多 GPU/多节点上预训练 Llama、Qwen、DeepSeek 等开源模型
- 对开源权重做 SFT 或 LoRA 微调
- 用 TitanRL 跑 GRPO/DAPO 后训练并保证训练与生成数值一致
- 研究和修改分布式并行策略的可读参考实现

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **A PyTorch-native platform for pretraining and post-training generative AI models at scale**
> L14: `torchtitan` is a clean-room, PyTorch-native implementation of large-scale
> L16: supervised fine-tuning to reinforcement learning, composing FSDP, tensor,

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/torchtitan 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 5935 --> 6124
    line [5950, 5966, 5979, 5989, 5999, 6003, 6006, 6018, 6039, 6047, 6058, 6061, 6063, 6068, 6074, 6080, 6081, 6083, 6084, 6087, 6090, 6094, 6097, 6103, 6107, 6109]
```

2026-11-23 5,950 → 2026-12-22 6,109（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fd66ad0781b6` · [字段定义](../../DATASET.md)*
