# Indras-Mirror/Xolotl

⭐ 627 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单张游戏显卡上本地运行大型 MoE 模型的推理引擎与服务器**

Xolotl 是一个本地 LLM 推理引擎与 OpenAI/Anthropic 兼容服务器，支持在单张 RTX 4090（24 GB）配合大内存与 NVMe 上运行 DeepSeek-V4.1-Flash、Qwen4-35B-A3B、ERNIE-5.5-Flash、GLM-5.3-Flash 等多个 MoE 与稠密模型。关键机制包括把专家权重分层到 VRAM/RAM/NVMe 的 expert tiering、自有量化格式（XQ/XQT）、运行时 LoRA 加载与可选 fast mode。基于 llama.cpp 固定提交构建，源码编译安装，面向 Linux/NVIDIA/CUDA 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张 RTX 4090 运行 552B 参数 MoE（DeepSeek-V4.1-Flash，512K 上下文）
- 提供 OpenAI 与 Anthropic 兼容的本地服务器
- 专家权重跨 VRAM/RAM/NVMe 分层的 expert tiering 与自有量化格式（XQ/XQT/EXL3）
- 运行时 LoRA/tensor override 加载与可选 fast mode 侧车文件

## 适用场景

- 在本地游戏 PC 上运行无法完整放入显存的大参数 MoE 模型
- 为编码 agent 任务提供本地推理服务器（OpenAI/Anthropic 兼容 API）
- 在 12-24 GB 显存的 NVIDIA 卡上按 RAM/NVMe 配置调优推理吞吐

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L111: Linux (or Windows 11 for DeepSeek-V4.1, docs/WINDOWS.md), an NVIDIA GPU, CUDA 12.x/13.x, and as much RAM as you ca

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 528 --> 636
    line [537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627]
```

2026-11-19 537 → 2026-12-18 627（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0b1eddacda65` · [字段定义](../../DATASET.md)*
