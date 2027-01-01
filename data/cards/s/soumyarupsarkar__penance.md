# soumyarupsarkar/penance

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/soumyarupsarkar/penance) · 个人维护

**修复消融模型提示注入脆弱性的 LoRA 后训练工具**

Penance 针对 Heretic 式消融（abliteration）导致模型降低对工具调用结果中不可信指令的抵抗这一问题，提供仅注意力层的轻量 LoRA 后训练修复，在不恢复拒绝行为的前提下降低提示注入风险。提供三组 MoE 架构的 LoRA 权重与合并后 checkpoint（BF16/FP8/NVFP4/GGUF），支持本地训练（约 2 小时、无需外部教师模型）、CAT-LoRA 缓存微调大模型尾部层，以及 torchrun DDP/FSDP2 多节点分布式训练。限制：主要面向 NVIDIA CUDA 与 DGX Spark 环境写就。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- attention-only LoRA 修复消融模型的提示注入脆弱性且不恢复拒绝
- 提供 LoRA 合并版与 GGUF 两种分发格式的权重表
- 支持 torchrun DDP 与 FSDP2 分片流式多节点训练
- CAT-LoRA 缓存冻结主干激活、仅微调尾部以训练大模型

## 适用场景

- 为已消融的本地模型恢复工具调用场景下的注入抵抗
- 按 README 配方在 DGX Spark 上本地训练与评估加固 LoRA
- 用 vLLM 或 llama.cpp 部署合并后的加固 checkpoint

## 场景标签

`网络安全` `微调` · 领域:学习与行业

## 证据(README 行号)

> L3: **Abliteration degrades prompt-injection resistance. Penance fixes this.**
> L9: Penance: Prompt-Injection Hardening Across Three MoE Architectures
> L11: *Standard LoRAs train locally in ~2h on 1–2× NVIDIA DGX Spark with no external teacher model. Built on vanilla PyTo

## 星数曲线

```mermaid
xychart-beta
    title "soumyarupsarkar/penance 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-16 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f67db4ce1317` · [字段定义](../../DATASET.md)*
