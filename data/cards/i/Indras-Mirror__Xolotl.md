# Indras-Mirror/Xolotl

⭐ 587 · C++ · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单台游戏 PC 上本地运行 552B MoE 大模型的推理引擎与服务器**

基于 Strata 引擎深度扩展的本地 LLM 推理引擎与服务器，提供 OpenAI 和 Anthropic 兼容接口。核心机制是 MoE 专家分层存储：把专家权重按层级分布在 VRAM、RAM 和 NVMe 上，使 DeepSeek-V4.1-Flash 全部 552B 参数在 RTX 4090 + 110 GB RAM 的机器上以约 33 tok/s 运行 agent 任务，512K 上下文。附带自有模型引擎（Inkling-2-Mini、GLM-5.3-Flash、ERNIE-5.5-Flash 等）、fast mode 有损加速、LoRA 加载与 abliteration 量化版本。面向希望在消费级硬件上本地运行大型 MoE 模型的用户，平台限定 Linux + NVIDIA。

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

- MoE 专家分层分布于 VRAM/RAM/NVMe，单卡 4090 + 110 GB RAM 运行 552B 模型
- OpenAI 与 Anthropic 兼容服务器接口
- 第二块 GPU 可作 expert tier（--remote-device）扩展
- fast mode 以 2-bit sidecar 文件加速解码（opt-in，约 1% token 变化）

## 适用场景

- 在一台游戏 PC 上本地运行超大 MoE 模型做编码 agent
- 通过本地 OpenAI 兼容接口为 agent 工具提供模型服务
- 在单张 24 GB 卡上运行 512K 上下文的小型模型（Inkling-2-Mini）
- 加载 LoRA / 概念编辑做无重训练的模型行为调整

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L18: > types - Xolotl's do; upstream llama.cpp does not. The plain XQ files use standard GGUF tiers.
> L82: keeps a 2-bit (Q2_K) copy of the two biggest expert formats (about half of those bytes) in a ~40 GB sidecar file an

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 308 --> 612
    line [426, 432, 333, 485, 506, 510, 513, 516, 519, 521, 527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587]
```

2026-11-01 426 → 2026-12-04 587（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bc84e18e3388` · [字段定义](../../DATASET.md)*
