# PaddlePaddle/PaddleFormers

⭐ 12,963 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/PaddlePaddle/PaddleFormers) · 组织维护 · 中文 README

**基于 PaddlePaddle 的大模型训练库，覆盖 LLM/VLM 预训练与后训练**

PaddleFormers 是基于 PaddlePaddle 搭建的 Transformers 风格库，提供 LLM 与 VLM 的训练与推理接口，API 设计与 Hugging Face Transformers 保持一致。支持 100+ 主流模型的预训练与后训练（CPT/SFT/LoRA/DPO），内置张量/流水线/专家并行、FP8 低精度训练与 Data Packing、Padding Free 等数据流优化；输出权重采用 Safetensors 格式，可与 FastDeploy、vLLM、SGLang 等部署工具衔接。环境依赖 Python≥3.12 与 CUDA≥13.0，另提供昆仑芯、天数智芯、沐曦、摩尔线程等国产芯片适配文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 100+ LLM/VLM 模型的预训练与 CPT/SFT/LoRA/DPO 后训练
- 提供张量并行、流水线并行、专家并行等分布式训练策略与 FP8 低精度训练
- 训练权重为 Safetensors 格式，可在 FastDeploy/vLLM/SGLang 中使用
- 适配昆仑芯 P800、天数天垓150、沐曦 C550 等国产芯片

## 适用场景

- 用 paddleformers-cli 对 Qwen、GLM、DeepSeek 等开源模型做 SFT/DPO 微调
- 在国产芯片集群上执行大模型预训练与后训练
- 训练支持 Function Call 或思考能力的模型
- 只安装 tokenizer/processor 做轻量文本处理

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: PaddleFormers 是基于百度深度学习框架 PaddlePaddle 搭建的 Transformers 库，旨在为 PaddlePaddle 生态提供与 Hugging Face Transformers 项目对等的模型接口
> L25: * **全流程能力支持：** PaddleFormers 实现了从预训练到后训练的全流程训练能力支持，其中后训练支持 CPT / SFT / SFT-LoRA / DPO / DPO-LoRA 等主流能力，帮助用户高效、便捷地完成
> L303: paddleformers-cli train ./examples/config/sft/full.yaml

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleFormers 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 12961 --> 12973
    line [12970, 12972, 12971, 12970, 12971, 12969, 12966, 12965, 12962, 12963, 12964, 12963, 12964, 12965, 12964, 12963]
```

2026-11-19 12,970 → 2026-12-18 12,963（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `82c80a276802` · [字段定义](../../DATASET.md)*
