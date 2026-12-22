# Hearmeman24/runpod-diffusion_pipe

⭐ 15 · Shell · AGPL-3.0 · 推送 2026-06-16 · [GitHub](https://github.com/Hearmeman24/runpod-diffusion_pipe) · 个人维护

**RunPod 一键部署模板：交互式跑 Flux/Wan 等 LoRA 训练**

面向 RunPod 云平台的 diffusion-pipe LoRA 训练模板，通过交互式 shell 脚本完成模型选择、API key 输入、数据集放置与训练参数配置，随后自动下载模型（带进度条）、生成图像/视频字幕并启动训练。支持 8 个模型（Flux、SDXL、Wan 1.3B/14B T2V/I2V、Qwen Image、Z Image Turbo 等），训练产出的 LoRA 文件保存至 output_folder。使用前需自备 Hugging Face token（Flux）与 Gemini API key（视频字幕），且部署依赖 RunPod 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式脚本覆盖模型选择、字幕生成、参数配置到训练启动全流程
- 支持 8 个模型：Flux、SDXL、Wan 系列、Qwen Image、Z Image Turbo 等
- 自动下载模型并生成图像/视频字幕，字幕可人工复核
- 训练前可修改 epochs、learning rate、LoRA rank 等参数

## 适用场景

- 在 RunPod 上零配置启动扩散模型 LoRA 微调
- 为图像或视频数据集自动生成字幕并训练对应 LoRA
- 按需在文生图与文/图生视频模型间选择训练目标

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L1: # HearmemanAI LoRA Trainer - Quick Start Guide
> L18: 1. **Model Selection** - Choose from 8 supported models (see below)

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/runpod-diffusion_pipe 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-21 15 → 2026-12-22 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f43e2d678f27` · [字段定义](../../DATASET.md)*
