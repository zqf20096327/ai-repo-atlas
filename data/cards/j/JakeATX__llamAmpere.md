# JakeATX/llamAmpere

⭐ 668 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**为 RTX 30 系显卡调优的 llama.cpp 推理运行时 fork**

面向 NVIDIA Ampere（sm_86）消费级 GPU 的 llama.cpp（mainline v1.0）定制版，集成自研 Ampere CUDA kernel、4-bit SJ-KVaRN KV cache、动态分层 KV 内存溢出、MTP/MoE 相关加速与 `--preset` 一键预设，支持 8 GB 到 24+ GB 显存的卡。以 Linux tar、Windows zip（内置 CUDA 12.4 运行时）、Docker 镜像三种形式发布，启动 llama-server 后提供 OpenAI 兼容 API 与 Web UI；README 列出各模型的量化下载与 RTX 30 系实测基准数据。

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

- 4-bit SJ-KVaRN KV cache 与分层 KV host-RAM failover
- 为 RTX 30 系提供 `--preset` 预设与 DFlash 2/MTP 加速
- 提供 OpenAI 兼容 server、Web UI 与 vision `--mmproj` 支持
- 发布 Linux tar、Windows zip 与 Docker 镜像

## 适用场景

- 在 RTX 3090/3080/3070 等显卡上本地运行大模型推理
- 低显存（8–12 GB）配置下运行长上下文模型
- 搭建本地 OpenAI 兼容 API 服务与聊天界面

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **llamAmpere** is llama.cpp (mainline v1.0) tuned for **NVIDIA RTX 30-series (Ampere, `sm_86`)** GPUs from 8 GB to 2
> L71: 1. Download the **Linux tar** (Ubuntu 22.04+), **Windows zip** (`llama-server.exe`, bundled CUDA 12.4 runtime), or 

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 387 --> 693
    line [412, 414, 435, 452, 462, 465, 468, 473, 481, 484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585, 588, 603, 635, 647, 651, 657, 668]
```

2026-11-24 412 → 2026-12-23 668（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `068c44d8ef78` · [字段定义](../../DATASET.md)*
