# JakeATX/llamAmpere

⭐ 603 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系显卡本地 LLM 推理的 llama.cpp 定制分支**

基于 llama.cpp mainline v1.0 的分支，针对 NVIDIA RTX 30 系（sm_86）8–24 GB 显卡调整：包含自定义 Ampere CUDA 内核、4 位 SJ-KVaRN KV cache（约缩小 4 倍会话显存占用）、Dynamic Tiered KV 主机内存溢出、按显卡分档的量化模型和 --preset 预设。通过 Releases 提供 Linux tar、Windows zip（捆绑 CUDA 12.4 运行时）与 Docker 镜像，llama-server 暴露 OpenAI 兼容 API 和 web UI。需 RTX 30 系 GPU 与 NVIDIA 驱动 R550+。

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

- 4 位 SJ-KVaRN KV cache 与 Dynamic Tiered KV 主机内存溢出
- 按 8/10/12/16/24 GB 显存档位的 --preset 预设与量化模型下载
- MTP/DFlash 2/DSpark 草稿机制实现多 token 并行验证
- 提供 Linux/Windows/Docker 分发与 OpenAI 兼容 server

## 适用场景

- 在 RTX 30 系消费级显卡上以 8–12 GB 显存运行 262K 长上下文模型
- 本地部署 llama-server 提供开放接口给应用调用
- 在 1–2 张 RTX 3090 上按预设运行 Qwen/Inkling 系列量化模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **llamAmpere** is llama.cpp (mainline v1.0) tuned for **NVIDIA RTX 30-series (Ampere, `sm_86`)** GPUs from 8 GB to 2
> L60: 1. Download the **Linux tar** (Ubuntu 22.04+), **Windows zip** (`llama-server.exe`, bundled CUDA 12.4 runtime), or 

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 379 --> 623
    line [399, 402, 405, 406, 412, 414, 435, 452, 462, 465, 468, 473, 481, 484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585, 588, 603]
```

2026-11-19 399 → 2026-12-18 603（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `af539d0f31e0` · [字段定义](../../DATASET.md)*
