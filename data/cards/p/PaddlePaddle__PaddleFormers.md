# PaddlePaddle/PaddleFormers

⭐ 12,955 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PaddlePaddle/PaddleFormers) · 组织维护 · 中文 README

**基于 PaddlePaddle 的大模型训练库：预训练/SFT/DPO 一站式**

基于百度 PaddlePaddle 搭建的 Transformers 库，为 PaddlePaddle 生态提供与 Hugging Face Transformers 对等的模型接口，覆盖 100+ LLM 与 VLM。训练流程覆盖预训练与后训练（CPT/SFT/SFT-LoRA/DPO），支持张量并行、流水线并行、专家并行、FP8 低精度训练等分布式策略，训练输出为 Safetensors 格式，可在 FastDeploy/vLLM/SGLang 中使用。API 设计与 HF Transformers 一致，提供 paddleformers-cli 命令行与 Docker 预置环境，并适配昆仑芯、天数智芯、沐曦等国产芯片。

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

- 支持 100+ 主流 LLM/VLM 的训练（DeepSeek-V3/V4、Qwen3 系列、GLM-4.5、ERNIE-4.5 等）
- 覆盖预训练到后训练全流程：CPT/SFT/LoRA/DPO，支持 Function Call 与 Thinking 能力训练
- 支持张量并行、流水线并行、专家并行与 FP8 低精度训练等分布式策略
- 输出 Safetensors 格式权重，可在 FastDeploy/vLLM/SGLang 等框架中使用

## 适用场景

- 用 PaddlePaddle 生态做大语言模型预训练或指令微调
- 对 VLM 进行 SFT/LoRA/DPO 等后训练与偏好对齐
- 在国产芯片（昆仑芯/天数/沐曦）上进行大模型训练
- 用 CLI 快速启动 SFT、偏好对齐等训练任务

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: PaddleFormers 是基于百度深度学习框架 PaddlePaddle 搭建的 Transformers 库，旨在为 PaddlePaddle 生态提供与 Hugging Face Transformers 项目对等的模型接口
> L25: * **全流程能力支持：** PaddleFormers 实现了从预训练到后训练的全流程训练能力支持，其中后训练支持 CPT / SFT / SFT-LoRA / DPO / DPO-LoRA 等主流能力，帮助用户高效、便捷地完成
> L297: PaddleFormers 在 API 设计上与 Hugging Face Transformers 保持了高度一致，使用示例如下：

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleFormers 星数(近 17 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 12953 --> 12967
    line [12966, 12965, 12962, 12963, 12964, 12963, 12964, 12965, 12964, 12963, 12960, 12958, 12957, 12956, 12954, 12955, 12955]
```

2026-11-30 12,966 → 2026-12-29 12,955（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ee677780ada0` · [字段定义](../../DATASET.md)*
