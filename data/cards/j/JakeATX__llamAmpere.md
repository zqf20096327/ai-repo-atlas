# JakeATX/llamAmpere

⭐ 647 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系显卡优化性能的 llama.cpp 本地推理 fork**

llama.cpp mainline v1.0 的分支，针对 NVIDIA Ampere（sm_86）8-24+ GB 显卡调优：自定义 Ampere CUDA 内核、4-bit SJ-KVaRN KV 缓存（长对话显存约省 4 倍）、动态分层 KV 主机内存溢写、热专家内存上限加 SSD 直读、safetensors 目录加载、OpenAI 兼容服务器与 --preset 预设。README 提供 24 GB 双卡与 8/10/12/16 GB 消费级卡的 100K 上下文基准数据。以 Linux tar、Windows zip、Docker 镜像分发，需 RTX 30 系 GPU 与 NVIDIA 驱动 R550+。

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

- 面向 RTX 30 系（Ampere, sm_86）GPU 的自定义 CUDA 内核与 KV 缓存压缩
- 4-bit SJ-KVaRN KV 缓存，8-12 GB 卡可运行 262K 上下文
- 提供 Linux tar、Windows zip 与 Docker 镜像三种分发形态
- 内置 OpenAI 兼容 API 服务器与 web UI，--preset 一键预设

## 适用场景

- 在 RTX 30 系消费级显卡上本地运行长上下文 LLM 推理
- 低显存（8-12 GB）配置下跑大上下文对话
- 通过 OpenAI 兼容服务器向本地应用提供推理接口

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # llamAmpere
> L3: **llamAmpere** is llama.cpp (mainline v1.0) tuned for **NVIDIA RTX 30-series (Ampere, `sm_86`)** GPUs from 8 GB to 2
> L69: 1. Download the **Linux tar** (Ubuntu 22.04+), **Windows zip** (`llama-server.exe`, bundled CUDA 12.4 runtime), or 

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 379 --> 658
    line [402, 405, 406, 412, 414, 435, 452, 462, 465, 468, 473, 481, 484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585, 588, 603, 635]
```

2026-11-20 402 → 2026-12-19 635（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b781af3f8ab2` · [字段定义](../../DATASET.md)*
