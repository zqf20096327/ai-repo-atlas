# Indras-Mirror/Xolotl

⭐ 603 · C++ · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单张游戏显卡本地运行大型 MoE 模型的推理引擎与 OpenAI 兼容服务器**

本地 LLM 推理引擎与服务器，将 MoE 模型的专家分层放置于 VRAM、固定内存区与 NVMe，使 552B 参数的 DeepSeek-V4.1-Flash 可在一台 RTX 4090（110 GB RAM）上以 33-41 tok/s 运行。内置针对多个模型的专用引擎、量化格式（XQ/XQT）、专家分层与推测解码（MTP/DFlash2），对外提供 OpenAI 与 Anthropic 兼容的本地服务端口。要求 Linux（或 Win11）、NVIDIA GPU 与 CUDA 12.x/13.x，需从源码编译构建。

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

- 专家分层机制：VRAM + 钉住内存 DMA + NVMe 协同放置 MoE 专家
- 提供 OpenAI/Anthropic 兼容的本地 API 服务端口
- 支持 XQ/XQT 量化、fast mode 侧车、LoRA 运行时加载与 looped adapters
- 内置 DeepSeek-V4.1、GLM-5.3-Flash、ERNIE-5.5-Flash、Qwen4-35B-A3B 等多模型引擎

## 适用场景

- 在一张 RTX 4090 上本地运行超大 MoE 代码模型供 agent 任务调用
- 用任何 OpenAI/Anthropic 兼容客户端接入本地推理端点
- 低显存显卡配合大内存与 NVMe 运行量化后的模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L130: python3 tools/v41/serve/serve_ds41.py --engine strata --config tools/v41/serve/strata-ds41.json --port 8150       
> L138: Then point any OpenAI- or Anthropic-compatible client at `http://127.0.0.1:<port>/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 504 --> 612
    line [513, 516, 519, 521, 527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 603]
```

2026-11-12 513 → 2026-12-11 603（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a1e99ffa412a` · [字段定义](../../DATASET.md)*
