# Indras-Mirror/Xolotl

⭐ 598 · C++ · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单张游戏显卡本地运行 MoE 大模型的推理引擎与服务器**

Xolotl 是一个本地 LLM 推理引擎与服务器，将 MoE 模型的专家分层放置于 VRAM、固定内存区和 NVMe，按路由请求逐层换入，使 552B 参数的 DeepSeek-V4.1-Flash 在单张 RTX 4090（110 GB RAM）上以 33-41 tok/s 运行。为 DeepSeek、GLM、ERNIE、Qwen 等模型提供各自引擎、量化与专家分层机制，通过 OpenAI/Anthropic 兼容 API 提供服务。限制：需 Linux（部分支持 Windows）、NVIDIA GPU、CUDA 12.x/13.x 与大量 RAM；其 XQT 量化文件需专用引擎，不兼容上游 llama.cpp。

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

- 专家跨 VRAM/RAM/NVMe 分层与预取机制
- 单 4090 上 DeepSeek-V4.1-Flash 552B 以 33-41 tok/s、512K 上下文运行
- 提供 OpenAI 与 Anthropic 兼容的本地服务器
- Qwen4-35B-A3B 完整 1M 上下文在单卡运行

## 适用场景

- 在消费级 PC 上本地运行超大 MoE 编码模型
- 给本地客户端提供 OpenAI 兼容 API 端点
- 在低显存显卡上以 RAM/NVMe 分层方式跑大模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L103: Linux (or Windows 11 for DeepSeek-V4.1, docs/WINDOWS.md), an NVIDIA GPU, CUDA 12.x/13.x, and as much RAM as you ca
> L137: Then point any OpenAI- or Anthropic-compatible client at `http://127.0.0.1:<port>/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 25 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 307 --> 624
    line [333, 485, 506, 510, 513, 516, 519, 521, 527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598]
```

2026-11-06 333 → 2026-12-06 598（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5febc8d02174` · [字段定义](../../DATASET.md)*
