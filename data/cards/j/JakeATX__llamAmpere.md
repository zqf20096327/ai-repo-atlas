# JakeATX/llamAmpere

⭐ 713 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系显卡的 llama.cpp fork，本地推理长上下文 LLM**

基于 llama.cpp mainline v1.0 的发行版，针对 NVIDIA RTX 30 系列（Ampere, sm_86）GPU 调优，覆盖 8 GB 至 24+ GB 显存。机制包括定制 Ampere CUDA 内核、4-bit SJ-KVaRN KV cache、动态分层 KV 到主存、专家模型的热门专家 RAM 常驻加 SSD 直读流式加载、MTP/DFlash 2 推测解码，以及 --preset 一键参数。提供 Linux tar、Windows zip（捆绑 CUDA 12.4 运行时）与 Docker 镜像，运行 llama-server 暴露 OpenAI 兼容 API 和 Web UI。README 附带各卡型的实测吞吐与 KLD/Top-1 质量指标表。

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

- llama.cpp fork，定制 sm_86 CUDA 内核与 4-bit SJ-KVaRN KV cache
- 8–12 GB 显存可运行 262K 上下文（Dynamic Tiered KV + LSA）
- --preset 一键配置，llama-server 提供 OpenAI 兼容 API 与 Web UI
- README 附带 RTX 3090 及 8/10/12/16 GB 卡的实测速度与质量表

## 适用场景

- 在 RTX 30 系消费级显卡上本地运行大上下文 GGUF 模型
- 小显存（8–12 GB）下运行 200K+ token 长上下文对话
- 通过 llama-server 的 OpenAI 兼容 API 在本地搭建推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **llamAmpere** is llama.cpp (mainline v1.0) tuned for **NVIDIA RTX 30-series (Ampere, `sm_86`)** GPUs from 8 GB to 2
> L75: 1. Download the **Linux tar** (Ubuntu 22.04+), **Windows zip** (`llama-server.exe`, bundled CUDA 12.4 runtime), or 

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 444 --> 737
    line [468, 473, 481, 484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585, 588, 603, 635, 647, 651, 657, 668, 676, 682, 688, 696, 702, 713]
```

2026-12-01 468 → 2026-12-30 713（+245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b9be35b73a90` · [字段定义](../../DATASET.md)*
