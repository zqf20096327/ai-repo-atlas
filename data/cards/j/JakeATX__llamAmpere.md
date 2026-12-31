# JakeATX/llamAmpere

⭐ 717 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系显卡优化的 llama.cpp 推理分支**

llama.cpp mainline v1.0 的分支，针对 NVIDIA Ampere（sm_86）架构 8–24+ GB 显存的 RTX 30 系 GPU 调整。机制上组合自定义 CUDA kernel、4-bit SJ-KVaRN KV cache、分层 KV 内存溢出到主机 RAM、MTP/DFlash 2 投机解码、`--preset` 一键预设，并提供 OpenAI 兼容的 llama-server 与 Web UI。以 Linux tar 与 Windows zip 预编译包发布（内含 CUDA 12.4 运行时），README 提供多档显存/模型组合的基准数据表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义 Ampere CUDA kernel 与 4-bit SJ-KVaRN KV cache（会话显存约减 4×）
- 8–12 GB 显存配置支持 262K 上下文（Dynamic Tiered KV + LSA）
- OpenAI 兼容 API 服务器与浏览器聊天 UI，`--preset` 一键预设
- 提供 RTX 3090 与 8/10/12/16 GB 实卡的 100K 深度基准数据

## 适用场景

- 在 RTX 30 系消费显卡上本地运行大上下文 GGUF 模型
- 8–12 GB 显存卡上跑 262K 长上下文推理
- 通过 OpenAI 兼容 API 在局域网提供本地 LLM 服务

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d61f892e891d` · [字段定义](../../DATASET.md)*
