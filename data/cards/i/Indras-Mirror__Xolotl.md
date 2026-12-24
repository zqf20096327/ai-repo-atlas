# Indras-Mirror/Xolotl

⭐ 638 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单台游戏 PC 上运行超大 MoE 本地模型的推理服务器**

面向 Linux/NVIDIA 环境的本地 LLM 推理引擎与服务器：通过自研引擎（部分源自 Strata/llama.cpp 移植）将 DeepSeek-V4.1-Flash、Qwen4-35B-A3B、GLM、ERNIE 等 MoE 模型的专家分层放置于显存、内存与 NVMe，并提供 OpenAI/Anthropic 兼容 API。自带 XQ/XQ-EXL3 量化格式（需专用引擎，不兼容上游 llama.cpp/Ollama）、运行时 LoRA、xol-release 机制让模型临时腾出 GPU 执行渲染/训练等任务。提供 Linux 与 Windows 一行脚本安装，安装时按硬件自动调优。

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

- 专家跨 VRAM/RAM/NVMe 分层，552B 模型可在 4090+3060 上运行
- OpenAI 与 Anthropic 兼容服务器，一行脚本安装并按硬件自调优
- xol-release：模型卸载让位给渲染/训练/构建任务后自动恢复会话
- 自研 XQ/XQ-EXL3 量化、Kintsugi 修复与运行时 LoRA

## 适用场景

- 在单张消费级显卡的游戏 PC 上本地运行超大 MoE 代码模型
- 用兼容 OpenAI API 的本地服务器替代云端调用做 agent 编码任务
- 让本地大模型在推理间隙把 GPU 让给渲染或训练作业

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash 1214, all 552 billion parameters, on one gaming PC at about 50 tok/s (RTX 4090 + 3060, DSpark; 
> L22: > - **XQ, XQT and XQ-EXL3 files need Xolotl's engines**, not upstream llama.cpp, Ollama or LM Studio: they use trel
> L41: It sets up the `xolotl` command, walks you through picking a model for your PC, downloads it from Hugging Face, bui

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 560 --> 645
    line [567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627, 631, 632, 633, 634, 636, 638]
```

2026-11-25 567 → 2026-12-24 638（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `57bafd4d0466` · [字段定义](../../DATASET.md)*
