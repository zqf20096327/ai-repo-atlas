# Indras-Mirror/Xolotl

⭐ 583 · C++ · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单张游戏显卡上本地运行 552B MoE 大模型的推理引擎**

Xolotl 是一个本地 LLM 推理引擎与服务器，基于 Strata 扩展而来，提供 OpenAI 和 Anthropic 兼容 API。它通过将 MoE 专家分层放置于 VRAM、RAM 与 NVMe，在 RTX 4090 + 110 GB RAM 的单机上以约 33 tok/s 运行 552B 参数模型，支持 512K 上下文、fast mode 侧影文件、第二张卡作为专家层（--remote-device）、LoRA 运行时加载与自研模型引擎（Inkling-2-Mini 等）。面向希望在本地硬件上运行大模型的用户，平台为 Linux + NVIDIA，MIT 许可。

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

- 单 RTX 4090 + 110 GB RAM 运行 552B MoE，agent 任务约 33 tok/s，fast mode 约 41 tok/s
- 提供 OpenAI 与 Anthropic 兼容服务器，支持工具调用与 thinking 开关
- MoE 专家分层到 VRAM/RAM/NVMe，第二张卡可作为专家层（--remote-device）
- 自带多个模型引擎，Inkling-2-Mini 在 24 GB 卡上实现 512K 上下文与视觉输入

## 适用场景

- 在没有数据中心硬件的单机游戏 PC 上本地运行超大 MoE 模型写代码
- 通过兼容 API 把本地大模型接入现有 agent 工作流
- 在 24 GB 显存的单卡上跑 512K 长上下文与视觉模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L18: > types - Xolotl's do; upstream llama.cpp does not. The plain XQ files use standard GGUF tiers.
> L33: - **27 Nov** - ERNIE-5.5-Flash preview, now served: OpenAI- and Anthropic-compatible server with tool calls and thi

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 308 --> 608
    line [380, 390, 406, 419, 426, 432, 333, 485, 506, 510, 513, 516, 519, 521, 527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583]
```

2026-10-28 380 → 2026-11-30 583（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bc8245caac78` · [字段定义](../../DATASET.md)*
