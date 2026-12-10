# PaddlePaddle/PaddleFormers

⭐ 12,964 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/PaddlePaddle/PaddleFormers) · 组织维护 · 中文 README

**基于 PaddlePaddle 的 LLM/VLM 预训练与后训练库**

PaddleFormers 是构建在 PaddlePaddle 之上的 Transformers 库，提供与 Hugging Face Transformers 对等的模型接口，覆盖 100+ 大语言模型与视觉语言模型的训练。支持张量/流水线/专家并行、FP8 低精度训练、CPT/SFT/LoRA/DPO 等后训练流程，输出兼容 Safetensors/Hugging Face 权重格式。环境要求 Python ≥ 3.12、CUDA ≥ 13.0，推荐 Docker 镜像安装；另适配昆仑芯、天数智芯、沐曦等国产计算平台。API 设计与 Hugging Face Transformers 保持一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 100+ LLM/VLM 模型的预训练与后训练（CPT/SFT/LoRA/DPO）
- 支持张量并行、流水线并行、专家并行及 FP8 低精度训练
- 训练产物兼容 Safetensors/Hugging Face 权重格式
- 适配昆仑芯 P800、天数天垓150、沐曦 C550 等国产芯片

## 适用场景

- 对 DeepSeek、Qwen、GLM、ERNIE 等开源模型做预训练或 SFT 微调
- 用 LoRA/DPO 做偏好对齐与模型迭代
- 在国产计算平台上进行大模型后训练
- 读取 tokenizer/processor 做文本处理与数据准备

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L9: PaddleFormers 是基于百度深度学习框架 PaddlePaddle 搭建的 Transformers 库，旨在为 PaddlePaddle 生态提供与 Hugging Face Transformers 项目对等的模型接口
> L25: * **全流程能力支持：** PaddleFormers 实现了从预训练到后训练的全流程训练能力支持，其中后训练支持 CPT / SFT / SFT-LoRA / DPO / DPO-LoRA 等主流能力，帮助用户高效、便捷地完成
> L291: ## 💻多硬件使用

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleFormers 星数(近 16 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 12961 --> 12973
    line [12971, 12969, 12970, 12969, 12970, 12972, 12971, 12970, 12971, 12969, 12966, 12965, 12962, 12963, 12964, 12964]
```

2026-11-11 12,971 → 2026-12-10 12,964（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7ff7c63e4e87` · [字段定义](../../DATASET.md)*
