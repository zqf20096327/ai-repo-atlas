# PaddlePaddle/PaddleFormers

⭐ 12,963 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/PaddlePaddle/PaddleFormers) · 组织维护 · 中文 README

**基于 PaddlePaddle 的大模型训练库：支持 LLM/VLM 预训练与后训练**

PaddleFormers 是构建在 PaddlePaddle 之上的 Transformers 库，API 设计与 Hugging Face Transformers 保持一致，提供 AutoTokenizer/AutoModelForCausalLM 等接口及 paddleformers-cli 命令行。核心功能是大语言模型与视觉语言模型的训练：支持预训练及 CPT/SFT/LoRA/DPO 后训练，内置张量并行、流水线并行、专家并行等分布式策略与 FP8 低精度训练。模型列表覆盖 DeepSeek、Qwen、GLM、ERNIE 等 100+ 模型；README 主要面向 GPU 训练场景，另提供昆仑芯、天数、沐曦、摩尔线程等国产芯片的适配文档。输出权重兼容 Safetensors 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 100+ LLM/VLM 模型的预训练与后训练（CPT/SFT/LoRA/DPO）
- 支持张量并行、流水线并行、专家并行等分布式训练策略
- 训练产出支持 Safetensors 格式，可在 FastDeploy/vLLM/SGLang 中使用
- 提供昆仑芯 P800、天数天垓150、沐曦 C550 等国产芯片适配

## 适用场景

- 基于 PaddlePaddle 生态做 LLM 预训练与 SFT/LoRA 微调
- 对 DeepSeek 等开源 MoE 模型进行大规模分布式训练
- 在国产计算芯片上运行大模型训练
- 使用 tokenizer/processor 处理文本而不安装训练依赖

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L9: PaddleFormers 是基于百度深度学习框架 PaddlePaddle 搭建的 Transformers 库，旨在为 PaddlePaddle 生态提供与 Hugging Face Transformers 项目对等的模型接口
> L25: * **全流程能力支持：** PaddleFormers 实现了从预训练到后训练的全流程训练能力支持，其中后训练支持 CPT / SFT / SFT-LoRA / DPO / DPO-LoRA 等主流能力，帮助用户高效、便捷地完成
> L271: paddleformers-cli train ./examples/config/sft/full.yaml

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleFormers 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 12961 --> 12973
    line [12970, 12971, 12969, 12970, 12969, 12970, 12972, 12971, 12970, 12971, 12969, 12966, 12965, 12962, 12963, 12963]
```

2026-11-08 12,970 → 2026-12-08 12,963（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `390bf9a5f67c` · [字段定义](../../DATASET.md)*
