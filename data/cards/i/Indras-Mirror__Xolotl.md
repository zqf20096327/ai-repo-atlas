# Indras-Mirror/Xolotl

⭐ 627 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单张游戏 PC 上本地运行前沿 MoE 大模型的推理引擎与服务端**

Xolotl 是一个 Linux/NVIDIA 平台的本地 LLM 推理项目，提供自研引擎与 OpenAI/Anthropic 兼容服务端，运行 DeepSeek-V4.1-Flash、Qwen4-35B-A3B、GLM-5.3-Flash、ERNIE-5.5-Flash 等模型的量化版本。核心机制为把 MoE 专家分层放到 VRAM、RAM 与 NVMe 上，配合自研量化格式（XQ/XQT）、专家分层（--remote-device 第二卡作 expert tier）、MTP 与可选的运行时 LoRA/tensor override。基于 llama.cpp 补丁构建，MIT 许可。README 给出基准数据均在 RTX 4090 + 110 GB RAM 的单机配置下测得。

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

- OpenAI- 与 Anthropic- 兼容的本地服务端，单卡运行 552B MoE 模型
- 专家分层机制：VRAM、RAM 与 NVMe 协同存储（XQ/XQT 量化格式）
- 可选快速模式：大专家的 2-bit 副本 sidecar 替换读取，提升解码速度
- 支持运行时 LoRA、tensor override 与 looped adapter 等可选增强

## 适用场景

- 在没有数据中心硬件的本地 PC 上运行大参数 MoE 模型做编码 agent 任务
- 本地部署 OpenAI 兼容 API 服务端供工具调用
- 在单张 4090 上以完整 1M 上下文运行 Qwen4-35B-A3B

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L137: python3 tools/v41/serve/serve_ds41.py --engine strata --config tools/v41/serve/strata-ds41.json --port 8150       

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 520 --> 630
    line [529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621]
```

2026-11-18 529 → 2026-12-17 621（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `85160c8b49b6` · [字段定义](../../DATASET.md)*
