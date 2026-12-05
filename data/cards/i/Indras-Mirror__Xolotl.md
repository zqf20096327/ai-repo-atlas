# Indras-Mirror/Xolotl

⭐ 590 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单台游戏 PC 上本地运行 552B MoE 大模型并提供兼容 API 的推理引擎**

Xolotl 是一个 Linux/NVIDIA 平台上的本地 LLM 推理引擎与服务端，核心机制是把 MoE 模型的专家分层放置在显存、固定内存区和 NVMe 三级存储中，按 router 请求预取。为 DeepSeek-V4.1、GLM-5.3-Flash、ERNIE-5.5-Flash、Inkling-2-Mini、Qwen 系列等提供各自的引擎与量化方案，统一暴露 OpenAI/Anthropic 兼容接口。构建基于固定的 llama.cpp 版本加补丁，需 CMake/Ninja 从源码编译，要求 CUDA 12.x/13.x。性能数字均基于一台 RTX 4090 + 110 GB RAM 的实测机器。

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

- MoE 专家在 VRAM/RAM/NVMe 三级存储间分层调度
- 提供 OpenAI 与 Anthropic 兼容的本地服务端
- DeepSeek-V4.1-Flash 552B 全参数在单卡 24 GB 上运行并支持 512K 上下文
- 可选 fast mode（2-bit 专家副本）与 LoRA/Looped 适配器扩展

## 适用场景

- 在没有数据中心硬件的本地 PC 上运行大型 MoE 代码模型
- 为本地开发工具提供 OpenAI 兼容的推理端点
- 在 12 GB 级显卡上以更低速度运行这些模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L132: Then point any OpenAI- or Anthropic-compatible client at `http://127.0.0.1:<port>/v1`.
> L136: A mixture-of-experts model only uses a few experts per token. Xolotl keeps every expert somewhere - the hottest in

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 308 --> 615
    line [432, 333, 485, 506, 510, 513, 516, 519, 521, 527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590]
```

2026-11-02 432 → 2026-12-05 590（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `66e45e0e0769` · [字段定义](../../DATASET.md)*
