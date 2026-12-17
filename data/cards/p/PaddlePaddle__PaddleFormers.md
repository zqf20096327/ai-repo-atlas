# PaddlePaddle/PaddleFormers

⭐ 12,964 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PaddlePaddle/PaddleFormers) · 组织维护 · 中文 README

**基于 PaddlePaddle 的 LLM/VLM 训练库，面向大模型训练开发者**

基于 PaddlePaddle 的 Transformers 风格库，API 设计与 Hugging Face Transformers 对齐，提供 100+ 主流 LLM 与 VLM 的预训练与后训练能力，覆盖 CPT/SFT/SFT-LoRA/DPO/DPO-LoRA，支持张量并行、流水线并行、专家并行等分布式训练策略与 FP8 低精度训练。提供 paddleformers-cli 命令行与 tokenizer/processor 轻量安装路径；训练产物为 Safetensors 格式，可在 FastDeploy/vLLM/SGLang 等推理框架中使用。GPU 环境要求 python≥3.12、CUDA≥13.0，另适配昆仑芯、天数、沐曦、摩尔线程等国产计算平台。README 含训练性能对比性表述（超越 Megatron-LM），未附数据出处，不在此采信。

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

- 支持 100+ LLM/VLM 模型的训练，含 DeepSeek-V3/V4、GLM-4.5、Qwen3 系列、ERNIE-4.5 系列等
- 后训练覆盖 CPT/SFT/SFT-LoRA/DPO/DPO-LoRA，支持 Function Call 与 Thinking 能力训练
- 支持张量/流水线/专家并行与 FP8 训练，提供 paddleformers-cli 训练命令
- 输出 Safetensors 格式，兼容 FastDeploy/vLLM/SGLang 部署；适配昆仑芯 P800 等国产芯片

## 适用场景

- 用 Paddle 生态对开源 LLM/VLM 做预训练或 SFT/LoRA 微调
- 对训练后的模型做 DPO 偏好对齐
- 在国产 GPU/XPU 平台上进行大模型后训练
- 只下载使用 tokenizer/processor 处理文本

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: PaddleFormers 是基于百度深度学习框架 PaddlePaddle 搭建的 Transformers 库，旨在为 PaddlePaddle 生态提供与 Hugging Face Transformers 项目对等的模型接口
> L25: * **全流程能力支持：** PaddleFormers 实现了从预训练到后训练的全流程训练能力支持，其中后训练支持 CPT / SFT / SFT-LoRA / DPO / DPO-LoRA 等主流能力，帮助用户高效、便捷地完成
> L308: * PaddleFormers 命令行工具

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleFormers 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 12961 --> 12973
    line [12969, 12970, 12972, 12971, 12970, 12971, 12969, 12966, 12965, 12962, 12963, 12964, 12963, 12964, 12965, 12964]
```

2026-11-18 12,969 → 2026-12-17 12,964（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3a86514f3d3d` · [字段定义](../../DATASET.md)*
