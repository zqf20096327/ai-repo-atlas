# Indras-Mirror/Xolotl

⭐ 641 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单台游戏 PC 上运行前沿 MoE 大模型的本地推理服务引擎**

面向 Linux/NVIDIA 环境的本地 LLM 推理与部署工具：一条安装脚本下载模型、构建引擎并生成按硬件自调优的启动器，通过 OpenAI/Anthropic 兼容服务器对外提供。核心机制包括自研 XQ/XQ-EXL3 量化格式、专家分层到第二张显卡、NVMe 换页、drafting、运行时 LoRA 与 Focus 思考压缩；xol-release 允许已加载模型临时让出 GPU 执行图片生成、训练等任务后恢复会话。限制：XQ 系列文件需自家引擎，不兼容上游 llama.cpp/Ollama/LM Studio，仅支持 x86_64 + NVIDIA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡/双卡运行 552B MoE 模型，专家分层与 NVMe 换页机制
- OpenAI 与 Anthropic 兼容服务器，一条命令自调优安装
- 运行时 LoRA、Focus 压缩文件与 drafting 等可选机制
- xol-release 让模型让出 GPU 执行外部任务后恢复会话

## 适用场景

- 在单张 RTX 4090 或 4090+3060 上本地部署超大 MoE 模型
- 用 OpenAI 兼容接口把本地模型接入下游应用
- 让本地模型在对话中调用 GPU 跑渲染或训练任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash 1214, all 552 billion parameters, on one gaming PC at about 60 tok/s (RTX 4090 + 3060, DSpark; 
> L22: > - **XQ, XQT and XQ-EXL3 files need Xolotl's engines**, not upstream llama.cpp, Ollama or LM Studio: they use trel
> L41: It sets up the `xolotl` command, walks you through picking a model for your PC, downloads it from Hugging Face, bui

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 571 --> 648
    line [577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627, 631, 632, 633, 634, 636, 638, 639, 642, 642]
```

2026-11-28 577 → 2026-12-27 642（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `09512f1b1635` · [字段定义](../../DATASET.md)*
