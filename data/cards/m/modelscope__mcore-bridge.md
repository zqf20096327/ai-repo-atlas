# modelscope/mcore-bridge

⭐ 108 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/modelscope/mcore-bridge) · [官网](https://swift.readthedocs.io/en/latest/Megatron-SWIFT/Mcore-Bridge.html) · 组织维护 · 中文 README

**为开发者提供 300+ 大模型的 Megatron-Core 定义库，简化训练**

由 ModelScope 社区开发的基于 Megatron-Core 生态的大语言与多模态大模型定义库，覆盖 300+ 纯文本模型与 200+ 多模态模型。支持全参训练与 LoRA 训练并兼容 PEFT，提供张量、流水线、序列、上下文、专家等多种并行策略，支持 safetensors 权重直接加载保存，可配合 Transformers、vLLM、SGLang 等推理框架。安装方式为 pip 或源码，训练用法可参考 ms-swift 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 300+ 纯文本与 200+ 多模态模型，含热门模型 Day 0 支持
- 支持多种 Megatron-Core 并行策略（张量/流水线/序列/上下文/专家/虚拟流水线）
- 兼容 PEFT 生态进行 LoRA 训练，权重直接加载保存为 safetensors
- 兼容 A10/A100/H100/B200、RTX 系列及 Ascend NPU 等硬件平台

## 适用场景

- 为最新开源大模型获取 Megatron 训练的定义与配置
- 用 ms-swift 对大模型做全参或 LoRA 微调
- 将已有 safetensors 权重迁移到 Megatron 训练流程
- 多模态模型在多 GPU 上进行并行训练

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L22: **mcore-bridge** is a large language model and multimodal large model definition library built on the Megatron-Core
> L29: - **Parallelism Techniques**: Supports multiple parallelism strategies provided by Megatron-Core, including tensor 
> L32: - **Ecosystem Compatibility**: Supports direct loading and saving of LoRA/full-parameter safetensors weights, with 

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/mcore-bridge 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-28", "2026-12-07"]
    y-axis "stars" 103 --> 109
    line [104, 106, 107, 108, 108]
```

2026-11-07 104 → 2026-12-07 108（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `17d556b4ef2d` · [字段定义](../../DATASET.md)*
