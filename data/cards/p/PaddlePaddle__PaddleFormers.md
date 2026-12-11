# PaddlePaddle/PaddleFormers

⭐ 12,964 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/PaddlePaddle/PaddleFormers) · 组织维护 · 中文 README

**基于 PaddlePaddle 的大模型训练 Transformers 库**

PaddleFormers 是基于 PaddlePaddle 框架的 Transformers 库，为 PaddlePaddle 生态提供与 Hugging Face Transformers 对等的模型接口，支持 100+ 主流 LLM 与 VLM 的预训练和后训练（CPT/SFT/LoRA/DPO）。支持张量并行、流水线并行、专家并行等分布式训练策略与 FP8 低精度训练。环境依赖 Python ≥ 3.12 与 CUDA ≥ 13.0，推荐 Docker 容器安装，另提供 pip 与源码安装方案，并适配昆仑芯、天数智芯、沐曦等国产芯片。训练产物采用 Safetensors 格式。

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

- 支持 100+ LLM/VLM 模型的训练，含 DeepSeek、Qwen、ERNIE 等系列
- 支持张量并行、流水线并行、专家并行等分布式训练策略与 FP8 训练
- 后训练支持 CPT/SFT/SFT-LoRA/DPO/DPO-LoRA 及 Function Call、Thinking 能力训练
- 训练产物为 Safetensors 格式，可在 FastDeploy/vLLM/SGLang 中使用

## 适用场景

- 在 PaddlePaddle 生态中预训练或微调大语言模型
- 对 VLM 模型做 SFT/LoRA 指令微调
- 在国产芯片（昆仑芯/天数/沐曦）上进行模型后训练

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: PaddleFormers 是基于百度深度学习框架 PaddlePaddle 搭建的 Transformers 库，旨在为 PaddlePaddle 生态提供与 Hugging Face Transformers 项目对等的模型接口
> L25: * **全流程能力支持：** PaddleFormers 实现了从预训练到后训练的全流程训练能力支持，其中后训练支持 CPT / SFT / SFT-LoRA / DPO / DPO-LoRA 等主流能力，帮助用户高效、便捷地完成
> L299: ## 🚀模型训练 & 部署

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleFormers 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 12961 --> 12973
    line [12969, 12970, 12969, 12970, 12972, 12971, 12970, 12971, 12969, 12966, 12965, 12962, 12963, 12964, 12964]
```

2026-11-12 12,969 → 2026-12-11 12,964（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `298dd3b6e02c` · [字段定义](../../DATASET.md)*
