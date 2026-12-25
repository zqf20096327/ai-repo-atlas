# Indras-Mirror/Xolotl

⭐ 639 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单台游戏 PC 上运行前沿 MoE 大模型的本地推理引擎与服务器**

面向 Linux/NVIDIA 消费级显卡的本地 LLM 推理项目：自带多个模型引擎（DeepSeek-V4.1、Qwen4、GLM、ERNIE 等），支持原生 EXL3 与 GGUF 格式及自有 XQ 量化、Kintsugi 修复、专家分层、运行时 LoRA 与投机解码，统一通过 OpenAI/Anthropic 兼容服务器提供。一行脚本安装并按硬件自调优；第二条显卡放置专家层而非切分。限制：XQ/XQ-EXL3 文件需用其自研引擎，不能由上游 llama.cpp/Ollama/LM Studio 读取。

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

- 单张 RTX 4090 上以 1M 上下文运行 Qwen4-35B-A3B（214-264 tok/s）
- 4090+3060 双卡运行 552B 参数的 DeepSeek-V4.1-Flash（约 60 tok/s、512K 上下文）
- 一个 OpenAI 与 Anthropic 兼容服务器统一提供多款模型
- xol-release 机制：模型让出 GPU 给图像生成/训练等任务，完成后带会话上下文返回

## 适用场景

- 在一张游戏显卡上本地运行超大规模 MoE 模型
- 用 OpenAI 兼容 API 在本地接入多款模型
- 让本地大模型在推理间隙调度 GPU 执行绘图、训练等作业

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash 1214, all 552 billion parameters, on one gaming PC at about 60 tok/s (RTX 4090 + 3060, DSpark; 
> L22: > - **XQ, XQT and XQ-EXL3 files need Xolotl's engines**, not upstream llama.cpp, Ollama or LM Studio: they use trel

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 566 --> 645
    line [572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627, 631, 632, 633, 634, 636, 638, 639]
```

2026-11-26 572 → 2026-12-25 639（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `80de4cf65243` · [字段定义](../../DATASET.md)*
