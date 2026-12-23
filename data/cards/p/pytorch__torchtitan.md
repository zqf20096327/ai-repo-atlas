# pytorch/torchtitan

⭐ 6,116 · Python · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/pytorch/torchtitan) · 组织维护

**给研究人员训练大规模生成式 AI 模型的 PyTorch 原生平台**

PyTorch 官方的大规模训练平台：同一套可读代码覆盖预训练、监督微调到强化学习，通过 DeviceMesh 与 DTensor 组合 FSDP2、张量、流水线、上下文与专家并行。提供 Llama、Qwen、DeepSeek 等模型的已验证 recipe，支持 MXFP8/NVFP4 低精度、分布式 checkpoint、TensorBoard/W&B 指标观测。需 Python 3.11+ 与 PyTorch nightly，性能数据报告至 512 GPU，采用 BSD 3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FSDP2/TP/PP/CP/EP 经 DeviceMesh 与 DTensor 组合为 N-D 并行布局
- TitanRL 在训练器与 vLLM 生成间复用模型定义，支持 batch-invariant 位级一致模式
- 提供 MXFP8/NVFP4 训练、激活检查点、CUDA graphs、FlashAttention 3/4 等技术
- 分布式 checkpoint 与 Hugging Face safetensors 直接读写及转换脚本

## 适用场景

- 在多 GPU/多节点上预训练 Llama、Qwen 等开源模型
- 对聊天数据做 SFT 或 LoRA 微调
- 用 GRPO/DAPO 等做 RL 后训练并复用训练器与生成器权重
- 研究并行策略组合与收敛性验证

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: `torchtitan` is a clean-room, PyTorch-native implementation of large-scale
> L16: supervised fine-tuning to reinforcement learning, composing FSDP, tensor,
> L23: - **Pretraining to RL in one stack.** TitanRL runs the

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/torchtitan 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5934 --> 6132
    line [5950, 5966, 5979, 5989, 5999, 6003, 6006, 6018, 6039, 6047, 6058, 6061, 6063, 6068, 6074, 6080, 6081, 6083, 6084, 6087, 6090, 6094, 6097, 6103, 6107, 6109, 6116]
```

2026-11-24 5,950 → 2026-12-23 6,116（+166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `87e2826a82d6` · [字段定义](../../DATASET.md)*
