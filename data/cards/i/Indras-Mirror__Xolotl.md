# Indras-Mirror/Xolotl

⭐ 610 · C++ · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单张游戏 PC 上本地运行大型 MoE 模型的推理引擎与服务器**

在 Linux、NVIDIA GPU 与 CUDA 环境下运行的本地 LLM 推理引擎与服务端，通过 OpenAI 与 Anthropic 兼容的 API 提供多个 MoE 模型的推理。核心机制包括将 expert 分层置于 VRAM、RAM 与 NVMe 的 expert tiering、自有量化格式（XQ/XQT）以及可选的 fast mode、LoRA 加载与 MTP/DFlash2 生成加速。基于 llama.cpp（pinned commit 打补丁）从源码构建；XQT 文件需其自有引擎读取，普通 XQ 文件使用标准 GGUF。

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

- 模型 expert 按 VRAM/RAM/NVMe 分层，可在单张 RTX 4090 上运行 552B MoE
- 提供 OpenAI 与 Anthropic 兼容的本地服务器
- 支持 in-situ 加载 LoRA、control vector 与 abliteration sidecar，无需合并或重量化
- 引擎内 LoRA 训练与 EXL3 格式原生读取（--exl3）

## 适用场景

- 在本地游戏 PC 上离线运行大参数 MoE 模型进行编码任务
- 通过 OpenAI 兼容 API 给本地 agent 提供模型服务
- 在低显存显卡上配合大内存与 NVMe 运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L107: Linux (or Windows 11 for DeepSeek-V4.1, docs/WINDOWS.md), an NVIDIA GPU, CUDA 12.x/13.x, and as much RAM as you ca
> L111: bash tools/xolotl/fetch-llama.sh   # llama.cpp at the pinned commit + tools/xolotl/ggml/xolotl-ggml.patch -> third

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 24 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 510 --> 619
    line [519, 521, 527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610]
```

2026-11-14 519 → 2026-12-13 610（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1be57e83313a` · [字段定义](../../DATASET.md)*
