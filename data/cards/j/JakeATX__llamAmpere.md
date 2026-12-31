# JakeATX/llamAmpere

⭐ 717 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系显卡优化的 llama.cpp 分支，本地运行 LLM**

该项目是 llama.cpp（mainline v1.0）的分支，针对 NVIDIA RTX 30 系（Ampere, sm_86）显卡（8–24+ GB 显存）调优。提供自定义 Ampere CUDA 内核、4-bit SJ-KVaRN KV 缓存、Dynamic Tiered KV 内存卸载、MTP/DFlash 2 投机解码、`--preset` 一键预设，以及 OpenAI 兼容的 llama-server 与 Web UI。面向在消费级 Ampere 显卡上本地运行大模型的用户。提供 Linux tar 与 Windows zip（内置 CUDA 12.4 运行时）下载，需 NVIDIA 驱动 R550+。基准数据在 docs/BENCHMARKS.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 RTX 30 系（sm_86）的定制 CUDA 内核与 4-bit SJ-KVaRN KV 缓存
- 8–12 GB 显卡可运行最高 262K 上下文的预设配置（如 --preset 8qwen4）
- OpenAI 兼容 API 的 llama-server 与内置 Web UI
- 按显存容量划分的模型量化档位与 --preset 一键预设

## 适用场景

- 在 RTX 3090 等消费级显卡上本地运行大语言模型
- 低显存（8–12 GB）配置下跑长上下文对话
- 通过 OpenAI 兼容接口在本地搭建推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **llamAmpere** is llama.cpp (mainline v1.0) tuned for **NVIDIA RTX 30-series (Ampere, `sm_86`)** GPUs from 8 GB to 2
> L75: 1. Download the **Linux tar** (Ubuntu 22.04+) or **Windows zip** (`llama-server.exe`, bundled CUDA 12.4 runtime) fr

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 449 --> 741
    line [473, 481, 484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585, 588, 603, 635, 647, 651, 657, 668, 676, 682, 688, 696, 702, 713, 717]
```

2026-12-02 473 → 2026-12-31 717（+244）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4b631b862529` · [字段定义](../../DATASET.md)*
