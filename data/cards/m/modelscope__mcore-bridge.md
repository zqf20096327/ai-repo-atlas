# modelscope/mcore-bridge

⭐ 108 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/modelscope/mcore-bridge) · [官网](https://swift.readthedocs.io/en/latest/Megatron-SWIFT/Mcore-Bridge.html) · 组织维护 · 中文 README

**给开发者用的 Megatron-Core 模型定义库，简化大模型训练**

由 ModelScope 社区开发的构建于 Megatron-Core 生态之上的大语言与多模态模型定义库，覆盖 300+ 文本模型与 200+ 多模态模型（Qwen、DeepSeek、GLM、MiniMax、Kimi、InternVL 等），支持 Day 0 适配。提供全参训练与 LoRA 训练，兼容 PEFT 生态与 Transformers/vLLM/SGLang 的 safetensors 权重直接加载保存，支持多种并行策略与 FP8 训练。通过 pip 或源码安装，训练流程可配合 ms-swift 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 300+ 文本模型与 200+ 多模态模型的 Megatron-Core 定义
- 支持张量/流水线/序列/上下文/专家/虚拟流水线并行策略
- 兼容 PEFT 的 LoRA 训练与 safetensors 权重直接加载保存
- 支持 A10/A100/H100/B200、RTX 系列及昇腾 NPU

## 适用场景

- 用 Megatron 对 Qwen/DeepSeek 等主流开源模型做全参训练
- 对多模态大模型做 LoRA 微调并导出增量权重
- 把自定义数据管线接入 Mcore-Bridge 做前向与损失计算

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L22: **mcore-bridge** is a large language model and multimodal large model definition library built on the Megatron-Core
> L28: - **Training Methods**: Supports both full-parameter training and LoRA training, with compatibility with the PEFT e
> L29: - **Parallelism Techniques**: Supports multiple parallelism strategies provided by Megatron-Core, including tensor 

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/mcore-bridge 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-28", "2026-11-29"]
    y-axis "stars" 103 --> 109
    line [104, 105, 104, 106, 107, 108, 108]
```

2026-10-27 104 → 2026-11-29 108（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `026d7cd04e18` · [字段定义](../../DATASET.md)*
