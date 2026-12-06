# vicharak-in/Axon-NPU-Guide

⭐ 39 · Shell · 推送 2026-10-29 · [GitHub](https://github.com/vicharak-in/Axon-NPU-Guide) · 组织维护

**Axon 单板机 NPU 工具链配置与模型部署教程**

面向 Axon（RK3576/RK3588）单板机使用者的指南仓库：讲解如何安装 rknn-toolkit2 完成自定义 CNN 模型到 .rknn 格式的转换（支持在 x86 PC 或 Axon 上转换），在板上安装 rknn-toolkit-lite2 与 librknn.so 运行模型；另含将 HuggingFace/GGUF 格式 LLM 转为 rkllm 格式并用 RKLLM C API 编译运行的步骤。附 LLM 与 CNN 模型（YOLO、Whisper、TTS 等）在该硬件上的基准数据，以及散热与频率脚本建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- rknn-toolkit2 模型转换与 rknn-toolkit-lite2 板上运行的分步安装指南
- HuggingFace/GGUF 模型转 rkllm 并用 C API 编译运行的流程
- Axon 上 LLM 与 CNN 模型的 tokens/s、FPS 基准数据
- max_freq.sh 脚本与主动散热建议

## 适用场景

- 为 Axon 板子的 NPU 配置 RockChip 工具链
- 把自定义 CNN 模型转成 .rknn 在板上跑推理
- 在 Axon 上量化并运行小型 LLM
- 评估 Axon NPU 跑视觉/语音模型的吞吐

## 场景标签

`教程课程` `模型量化` · 领域:学习与行业

## 证据(README 行号)

> L1: # Axon-NPU-Guide
> L2: This repository contains guide on how to setup toolkits to use NPU present on Axon for running various AI/ML/DL mode
> L139: ### How to convert LLM models from huggingface or gguf file to rkllm format and run on Axon

## 星数曲线

```mermaid
xychart-beta
    title "vicharak-in/Axon-NPU-Guide 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-06 38 → 2026-12-06 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ca40c7f96ffd` · [字段定义](../../DATASET.md)*
