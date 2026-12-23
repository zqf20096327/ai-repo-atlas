# Indras-Mirror/Xolotl

⭐ 636 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单台游戏 PC 上本地运行大型 MoE 模型的推理服务端**

面向 Linux/NVIDIA 单机的本地 LLM 推理服务：通过自有引擎在消费级显卡（RTX 40 系列）上以量化格式运行 552B 级 MoE 模型及多款 Qwen/GLM/ERNIE 等模型，专家分层分布在 VRAM、RAM 与 NVMe 之间，提供 OpenAI 与 Anthropic 兼容的服务端接口。附带 xol-release 机制让常驻模型让出 GPU 执行图片生成、训练等任务后自动恢复，以及运行时 LoRA、fast mode 等可选增强。仅支持 x86_64 NVIDIA，一行脚本安装。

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

- 552B DeepSeek-V4.1-Flash 经 XQ-EXL3 量化后可在 4090+3060 上以约 37-45 tok/s 运行，512K 上下文
- 专家分层于 VRAM/RAM/NVMe，放不下的部分在运行时从 NVMe 读取
- xol-release：模型卸载让出整块 GPU 执行任务，完成后带原对话恢复
- OpenAI 与 Anthropic 兼容服务端，安装脚本按硬件自选模型并生成启动器

## 适用场景

- 在没有数据中心硬件的个人 PC 上本地运行超大 MoE 模型
- 为本地编码 agent 提供自托管推理端点
- 让常驻大模型在空闲间隙把 GPU 交给渲染、训练等任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash 1214, all 552 billion parameters, on one gaming PC at 42-45 tok/s (RTX 4090 + 3060, DSpark) wit
> L22: > - **XQ, XQT and XQ-EXL3 files need Xolotl's engines**, not upstream llama.cpp, Ollama or LM Studio: they use trel
> L41: It sets up the `xolotl` command, walks you through picking a model for your PC, downloads it from Hugging Face, bui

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `18bbbbe2faf3` · [字段定义](../../DATASET.md)*
