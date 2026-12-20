# Indras-Mirror/Xolotl

⭐ 632 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单张游戏显卡本地运行 552B MoE 大模型的推理引擎与服务器**

基于 Strata 引擎扩展的本地 LLM 推理与推理服务项目，为 DeepSeek-V4.1-Flash、Qwen4-35B-A3B、GLM-5.3-Flash、ERNIE-5.5-Flash、Inkling-2-Mini 等模型提供自有引擎、量化文件（XQ/XQT/GGUF）与专家分层（VRAM/RAM/NVMe）调度，通过 OpenAI 与 Anthropic 兼容接口对外服务。运行于 Linux/Windows 11 + NVIDIA GPU + CUDA。快速模式以 2-bit 副本换取约 +26% 解码速度；LoRA、张量覆盖、循环层等均为可选开关。源码以 cmake 构建，需自行下载模型文件。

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

- DeepSeek-V4.1-Flash（552B）在单卡 RTX 4090 上以 33-41 tok/s 运行，512K 上下文
- Qwen4-35B-A3B 在单张 4090 上以 214-264 tok/s 解码并支持完整 1M 上下文
- 专家跨 VRAM、RAM、NVMe 分层放置；第二张显卡作为专家层（--remote-device）
- OpenAI 与 Anthropic 兼容服务器；可选 LoRA 堆叠、张量覆盖、fast mode 等开关

## 适用场景

- 在单张消费级显卡的工作站上本地运行超大 MoE 模型做编码 Agent 任务
- 通过 OpenAI/Anthropic 兼容接口把本地模型接入现有工具链
- 在 12 GB 级显卡与有限内存的机器上按文档调配分层运行模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L118: bash tools/xolotl/fetch-llama.sh   # llama.cpp at the pinned commit + tools/xolotl/ggml/xolotl-ggml.patch -> third
> L114: Linux (or Windows 11 for DeepSeek-V4.1, docs/WINDOWS.md), an NVIDIA GPU, CUDA 12.x/13.x, and as much RAM as you ca

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 538 --> 640
    line [546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627, 631, 632]
```

2026-11-21 546 → 2026-12-20 632（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `de5217f2fc57` · [字段定义](../../DATASET.md)*
