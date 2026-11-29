# Indras-Mirror/Xolotl

⭐ 578 · C++ · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单台游戏 PC 上本地运行 552B MoE 大模型的推理引擎与服务器**

基于 Strata 引擎扩展的本地 LLM 推理与服务平台：在 RTX 4090 + 110 GB 内存的单机上通过将 MoE 专家分层放置于 VRAM/RAM/NVMe 来运行 DeepSeek-V4.1-Flash 等模型，提供 OpenAI 与 Anthropic 兼容的服务器接口，支持工具调用、512K 上下文、fast mode 2-bit sidecar、LoRA 运行时加载与训练、多 GPU 专家分层。Linux/Windows 11 + NVIDIA GPU，需从源码用 CMake/Ninja 编译，模型文件需另行下载（GGUF/XQ 格式）。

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

- MoE 专家跨 VRAM、RAM、NVMe 分层放置
- OpenAI 与 Anthropic 兼容服务器，带工具调用与 thinking 开关
- fast mode 用 ~40 GB 2-bit sidecar 文件提升解码速度（有损、opt-in）
- 支持 LoRA 运行时加载与训练、双卡专家分层

## 适用场景

- 在单张游戏 GPU 上本地运行超大 MoE 模型
- 本地部署编码 agent 的推理后端
- 在 12-24 GB 显存的卡上运行大上下文模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L106: Linux (or Windows 11 for DeepSeek-V4.1, docs/WINDOWS.md), an NVIDIA GPU, CUDA 12.x/13.x, and as much RAM as you ca
> L109: git clone https://github.com/Indras-Mirror/Xolotl.git xolotl && cd xolotl

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 309 --> 602
    line [365, 380, 390, 406, 419, 426, 432, 333, 485, 506, 510, 513, 516, 519, 521, 527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578]
```

2026-10-27 365 → 2026-11-29 578（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1b90aa88b3a5` · [字段定义](../../DATASET.md)*
