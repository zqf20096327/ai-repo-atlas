# xero00000/expert-streaming-engine

⭐ 37 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**让已有 PC 本地运行更大 MoE 模型的推理引擎与桌面应用**

Expert Streaming Engine（ESE）是基于 ik_llama.cpp 与 llama.cpp 构建的本地推理引擎，附带 ESE Studio 桌面/Android 应用。它将 NVIDIA GPU VRAM、系统 RAM 与 NVMe SSD 组成统一分层内存（VRAM L1→Pinned RAM L2→io_uring NVMe L3），通过 CUDA Graph 内的专家流式执行、TurboKV 压缩、推测解码等机制在消费级硬件上运行 26B–95B MoE 模型与长上下文。查找模型、本地聊天、跨 SSD/RAM/GPU 运行稀疏模型；提供 CPU-only 包；集成 OpenAI 兼容 /v1/chat/completions 服务器（AI Hotspot）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 层专家流式执行：VRAM→Pinned RAM→io_uring NVMe，含 4 KiB 槽位 NVMe 缓存与预测预取
- TurboKV 3.0 压缩下单卡 10 GB VRAM 支持 1M 上下文（4.06 GiB KV）
- ESE Studio 桌面端与 Android 原生端（Tauri v2），含 Mission Control HUD、AI Hotspot 局域网 OpenAI 兼容服务器
- 通用推测解码 2.0（DSpark/DFlash2/SAM）与离线 DWQ 校准

## 适用场景

- 在 16 GB 内存消费级 PC 上本地运行几十 B 参数的 MoE 大模型
- 在 Android 旗舰手机上本地运行并聊天 26B/35B 模型
- 通过局域网 OpenAI 兼容 API 向其他设备提供本地推理服务
- 管理 GGUF 模型并保存每模型配置一键切换

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Expert Streaming Engine (ESE) is a local inference engine and desktop app built on `ik_llama.cpp` and `llama.cpp`. I
> L53: ESE Studio runs natively on Android (Tauri v2) with responsive mobile layouts, **Saved Per-Model Profiles** (1-tap 

## 星数曲线

```mermaid
xychart-beta
    title "xero00000/expert-streaming-engine 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 20 --> 38
    line [21, 22, 25, 26, 29, 30, 31, 33, 35, 36, 37]
```

2026-11-29 21 → 2026-12-28 37（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `363e25784d21` · [字段定义](../../DATASET.md)*
