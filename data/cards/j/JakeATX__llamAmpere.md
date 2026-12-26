# JakeATX/llamAmpere

⭐ 696 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系显卡的 llama.cpp 性能调优分支**

基于 llama.cpp mainline v1.0 的分支，针对 NVIDIA RTX 30 系（Ampere sm_86）8-24+ GB 显卡调优：自定义 Ampere CUDA 内核、4-bit SJ-KVaRN KV 缓存（会话内存约降 4 倍）、KV 到主机内存的分层溢出、MoE 热专家 RAM+SSD 流式读取、safetensors/EXL3 加载、MTP 多 token 预测草稿。提供 Linux tar、Windows zip（捆绑 CUDA 运行时）、Docker 镜像与 OpenAI 兼容服务器及 Web UI。需 RTX 30 系 GPU 与 R550+ 驱动。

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

- 针对 sm_86 的自定义 CUDA 内核与 4-bit SJ-KVaRN KV 缓存
- 8-12 GB 显卡 262K 上下文配置（Dynamic Tiered KV + LSA）
- MTP/DFlash 2 草稿预测与 P2P 双卡并行
- OpenAI 兼容 API 服务器与 Web UI，--preset 一键配置

## 适用场景

- 在 RTX 3090/3080 等消费级显卡上本地运行大模型长上下文推理
- 8-12 GB 显存跑 262K 上下文的 Qwen/Mistral 类模型
- 搭建本地 OpenAI 兼容 API 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **llamAmpere** is llama.cpp (mainline v1.0) tuned for **NVIDIA RTX 30-series (Ampere, `sm_86`)** GPUs from 8 GB to 2
> L74: 1. Download the **Linux tar** (Ubuntu 22.04+), **Windows zip** (`llama-server.exe`, bundled CUDA 12.4 runtime), or 

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 429 --> 711
    line [452, 462, 465, 468, 473, 481, 484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585, 588, 603, 635, 647, 651, 657, 668, 676, 682, 688]
```

2026-11-27 452 → 2026-12-26 688（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6734aa3a3284` · [字段定义](../../DATASET.md)*
