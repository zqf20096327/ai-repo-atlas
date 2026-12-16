# Indras-Mirror/Xolotl

⭐ 621 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单张游戏 GPU 上本地运行超大 MoE 模型的推理引擎与服务器**

Xolotl 是 Linux/NVIDIA 平台的本地 LLM 推理引擎与服务器（MIT 许可），在单台游戏 PC（RTX 4090 + 110 GB RAM + NVMe）上运行 DeepSeek-V4.1-Flash、Qwen4-35B-A3B 等多个 MoE 与稠密模型，统一提供 OpenAI 与 Anthropic 兼容接口。机制包括专家分层到 VRAM/RAM/NVMe、自研 XQT trellis 量化格式、运行时 LoRA 与张量覆盖（免合并重量化）、fast mode 二副本压缩、原生读取 EXL3 格式，以及引擎内置 LoRA 训练。XQT 文件需专用引擎，不兼容上游 llama.cpp。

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

- OpenAI 与 Anthropic 兼容服务器，多模型统一接入
- 专家分层跨 VRAM/RAM/NVMe，552B MoE 在单台 PC 运行
- 运行时 LoRA/张量覆盖，免合并免重量化
- 原生读取 EXL3 格式，引擎内 LoRA 训练

## 适用场景

- 在单张 RTX 4090 上本地运行大参数 MoE 模型
- 为本地 agent 编码任务提供兼容 API 的推理服务
- 对量化模型做运行时 LoRA 微调与修复

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L22: > standard GGUF types.
> L73: **One RTX 4090 (24 GB) · Ryzen 7 5700X · 110 GB DDR4 · one NVMe drive.** Every number is measured on that machine,

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 518 --> 629
    line [527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620]
```

2026-11-17 527 → 2026-12-16 620（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `29ab9bf041ce` · [字段定义](../../DATASET.md)*
