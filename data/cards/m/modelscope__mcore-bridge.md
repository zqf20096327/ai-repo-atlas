# modelscope/mcore-bridge

⭐ 114 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/modelscope/mcore-bridge) · [官网](https://swift.readthedocs.io/en/latest/Megatron-SWIFT/Mcore-Bridge.html) · 组织维护 · 中文 README

**基于 Megatron-Core 的大模型训练定义库，覆盖 500+ 模型**

ModelScope 社区开发的 LLM 与多模态模型定义库，为 300+ 文本模型和 200+ 多模态模型提供 Megatron-Core 模型定义，目标是让 Megatron 训练像 Transformers 一样简单。支持全参数与 LoRA 训练（兼容 PEFT）、多种并行策略、FP8/MTP/packing 等多模态特性；safetensors 权重可直接与 Transformers/vLLM/SGLang 等推理框架互通。训练用法需参考 ms-swift 项目，README 提供 pip、uv、源码三种安装方式与推荐运行环境表。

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

- 支持 300+ 文本模型与 200+ 多模态模型，含热门模型 Day 0 支持
- 支持全参数与 LoRA 训练，兼容 PEFT 生态
- 支持张量/流水线/序列/上下文/专家并行等多种 Megatron-Core 并行策略
- 权重可直接与 Transformers、vLLM、SGLang 互通

## 适用场景

- 用 Megatron-Core 训练 Qwen/DeepSeek/GLM 等主流开源大模型
- 对大模型做 LoRA 微调并导出增量权重用于推理
- 在多卡环境配置流水线/专家并行进行分布式训练

## 场景标签

`多模态` `微调` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L22: **mcore-bridge** is a large language model and multimodal large model definition library built on the Megatron-Core
> L26: - **Model Coverage**: Supports 300+ text-only large language models and 200+ multimodal large models, with Day 0 su
> L29: - **Parallelism Techniques**: Supports multiple parallelism strategies provided by Megatron-Core, including tensor 

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/mcore-bridge 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 107 --> 115
    line [108, 109, 110, 112, 113, 114, 114]
```

2026-12-04 108 → 2027-01-02 114（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c7f1f87ab2fc` · [字段定义](../../DATASET.md)*
