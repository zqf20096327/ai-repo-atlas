# Indras-Mirror/Xolotl

⭐ 631 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单台游戏 PC 上本地运行 552B MoE 大模型的推理引擎与服务端**

Xolotl 是一个本地 LLM 推理引擎与推理服务端，在一张 RTX 4090 加 110 GB RAM 的 PC 上以 33-41 tok/s 运行 DeepSeek-V4.1-Flash（552B MoE），并提供 Qwen4-35B-A3B、GLM-5.3-Flash、ERNIE-5.5 等多款模型的自有引擎实现。核心机制是把专家分层存放在 VRAM、RAM 与 NVMe 上，支持自有 XQ/XQT 量化格式、运行时 LoRA 叠加、fast mode 模式，并通过 OpenAI/Anthropic 兼容 API 对外提供推理服务，采用 MIT 许可。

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

- 单张 RTX 4090 运行 552B MoE 模型（专家分层存储于 VRAM/RAM/NVMe）
- OpenAI- 与 Anthropic- 兼容的服务端
- 运行时 LoRA 叠加与 tensor override（无需重新量化）
- 自有 XQ/XQT 量化格式与 fast mode 侧车文件

## 适用场景

- 在消费级 GPU 上本地运行超大 MoE 模型做 agent 编码任务
- 需要 OpenAI 兼容 API 的本地推理服务
- 在 12 GB 显卡上以较低速度运行大模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L112: Linux (or Windows 11 for DeepSeek-V4.1, docs/WINDOWS.md), an NVIDIA GPU, CUDA 12.x/13.x, and as much RAM as you ca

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `81670364ccb0` · [字段定义](../../DATASET.md)*
