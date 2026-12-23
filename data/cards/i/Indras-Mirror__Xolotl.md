# Indras-Mirror/Xolotl

⭐ 636 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护 · 中文 README

**单张游戏显卡上本地运行前沿 MoE 大模型的推理引擎与服务端**

在 Linux/Windows + NVIDIA 硬件上本地运行 DeepSeek-V4.1-Flash、Qwen4-35B-A3B、GLM-5.3-Flash、ERNIE-5.5-Flash 等 MoE 与稠密模型，专家张量分层放置于 VRAM、RAM 与 NVMe；自带多模型引擎，支持 GGUF 与 EXL3 格式、XQ 自有量化、运行时 LoRA、专家分层与 fast mode，并通过一个 OpenAI 与 Anthropic 兼容的服务端对外提供。一行安装脚本检测硬件后列出适配模型并生成按硬件自动调参的启动器。许可为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 552B DeepSeek-V4.1-Flash 在 RTX 4090 + 双卡环境下以 42-45 tok/s 解码，512K 上下文
- Qwen4-35B-A3B 在单张 4090 上 214-264 tok/s、完整 1M 上下文
- 专家分层跨 VRAM/RAM/NVMe，安装器按硬件自动选择模型并调参
- 统一 OpenAI- 与 Anthropic- 兼容服务端，支持运行时 LoRA 与 XQ/XQ-EXL3 自有量化格式

## 适用场景

- 在没有数据中心硬件的单机游戏 PC 上本地运行超大 MoE 模型
- 通过本地兼容 API 服务端为编码 agent 提供模型推理
- 在有限 VRAM 下用 NVMe 分层跑超大量化模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash 1214, all 552 billion parameters, on one gaming PC at 42-45 tok/s (RTX 4090 + 3060, DSpark) wit
> L26: > - **XQ, XQT and XQ-EXL3 files need Xolotl's engines**, not upstream llama.cpp / Ollama / LM Studio: XQT is trelli
> L43: It sets up the `xolotl` command, walks you through picking a model for your PC, downloads it from Hugging Face, bui

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 553 --> 643
    line [560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627, 631, 632, 633, 634, 636]
```

2026-11-24 560 → 2026-12-23 636（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c4eb58ff7389` · [字段定义](../../DATASET.md)*
