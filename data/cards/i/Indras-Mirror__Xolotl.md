# Indras-Mirror/Xolotl

⭐ 599 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单台游戏 PC 运行大 MoE 模型的本地推理服务器**

Xolotl 是一个本地 LLM 推理引擎与服务器，通过将 MoE 专家分层放置在 VRAM、锁页 RAM 与 NVMe 上，使单张 RTX 4090 配大内存的 PC 能运行 DeepSeek-V4.1-Flash 等大参数模型并提供服务。支持 Qwen4-35B-A3B、GLM-5.3-Flash、ERNIE-5.5-Flash、Inkling-2-Mini 等模型的专属引擎、量化文件（XQ/XQT）、LoRA/Looped 适配器与 fast mode 侧车，对外暴露 OpenAI/Anthropic 兼容 API。基于 Strata，拉取固定 commit 的 llama.cpp 并打补丁，需 CMake 编译，Linux（部分模型支持 Windows 11）+ NVIDIA GPU + CUDA。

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

- 专家分层存储（VRAM/RAM/NVMe），单卡运行 552B MoE
- OpenAI 与 Anthropic 兼容的本地 API 服务器
- 提供多模型专属引擎与 XQ/XQT 量化文件格式
- 支持 LoRA、Looped 适配器与 opt-in fast mode

## 适用场景

- 在没有数据中心硬件的本地 PC 上跑大参数 MoE 模型
- 给 OpenAI 兼容客户端提供本地推理后端
- 在 24 GB 显卡上做长上下文（1M）推理实验

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash, all 552 billion parameters, on one gaming PC at 33 tok/s on real agent tasks (41 in fast mode)
> L109: bash tools/xolotl/fetch-llama.sh   # llama.cpp at the pinned commit + tools/xolotl/ggml/xolotl-ggml.patch -> third
> L139: Then point any OpenAI- or Anthropic-compatible client at `http://127.0.0.1:<port>/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 307 --> 625
    line [333, 485, 506, 510, 513, 516, 519, 521, 527, 529, 537, 542, 546, 552, 560, 567, 572, 573, 577, 578, 583, 586, 587, 590, 598, 599]
```

2026-11-07 333 → 2026-12-07 599（+266）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `fa3239559a64` · [字段定义](../../DATASET.md)*
