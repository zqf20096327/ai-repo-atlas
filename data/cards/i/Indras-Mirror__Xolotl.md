# Indras-Mirror/Xolotl

⭐ 642 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单张游戏显卡本地运行前沿 MoE 大模型的推理引擎与服务器**

面向消费级 NVIDIA 显卡的本地 MoE 模型推理引擎与服务器：为 DeepSeek-V4.1、Qwen4-35B-A3B、GLM-5.3 等模型提供专用引擎，支持自研 XQ/XQ-EXL3 量化格式与 GGUF，以 OpenAI/Anthropic 兼容 API 对外服务。附带运行时 LoRA 加载、专家分层到第二张卡、xol-release 任务换卡机制。安装脚本自动下载模型、编译引擎并生成启动器。仅支持 Linux/Windows x86_64 + NVIDIA，MIT 许可。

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

- 单卡 4090 运行 Qwen4-35B-A3B 并支持 1M 上下文
- 自研 XQ/XQ-EXL3 量化格式与 GGUF 并存
- OpenAI 与 Anthropic 兼容服务器
- xol-release：模型让出 GPU 执行外部任务后热恢复会话

## 适用场景

- 在游戏 PC 上本地运行 552B 参数的 MoE 大模型
- 通过 OpenAI 兼容 API 在本机提供多个前沿模型服务
- 让本地大模型在对话中调度 GPU 任务（渲染/训练/构建）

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 567 --> 648
    line [573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627, 631, 632, 633, 634, 636, 638, 639, 642]
```

2026-11-27 573 → 2026-12-26 642（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `86a7f8ae96da` · [字段定义](../../DATASET.md)*
