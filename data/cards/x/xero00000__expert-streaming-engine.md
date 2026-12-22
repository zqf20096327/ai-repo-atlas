# xero00000/expert-streaming-engine

⭐ 33 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**消费级 PC 上运行大型本地 MoE 模型的推理引擎与桌面应用**

基于 ik_llama.cpp 与 llama.cpp 构建的本地推理引擎及桌面应用 ESE Studio，将 NVIDIA GPU、系统内存与 NVMe SSD 组织为统一的层级存储，用 CUDA Graph 内的专家流式执行在消费级硬件上运行 26B–95B 级 MoE 模型并支持最高 1M token 上下文。提供 Windows/Linux 桌面版与 Android 版（Tauri v2），含模型发现、聊天界面、OpenAI 兼容 API 服务器（AI Hotspot）与 Mission Control 监控 HUD；也提供 CPU-only 包。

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

- 跨 VRAM/内存/NVMe 三层专家流式执行，支持 26B–95B MoE 模型与最高 1M token 上下文
- 桌面（Windows/Linux）与 Android 原生应用，含模型发现、聊天与 OpenAI 兼容 LAN API 服务器
- 提供 --auto-vram 多 GPU 显存管理与 CPU-only 运行包
- 附带 Mission Control HUD 监控与每模型配置档案

## 适用场景

- 在现有消费级 GPU 与 SSD 上本地运行大参数 MoE 模型
- 需要长上下文（128K–1M）本地推理的场景
- 在 Android 旗舰手机上本地运行量化 GGUF 模型
- 通过 LAN 内 OpenAI 兼容端点为其他应用提供本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Expert Streaming Engine (ESE) is a local inference engine and desktop app built on `ik_llama.cpp` and `llama.cpp`. I
> L47: ESE Studio runs natively on Android (Tauri v2) with responsive mobile layouts, **Saved Per-Model Profiles** (1-tap 

## 星数曲线

```mermaid
xychart-beta
    title "xero00000/expert-streaming-engine 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 20 --> 34
    line [21, 22, 25, 26, 29, 30, 31, 33, 33]
```

2026-11-23 21 → 2026-12-22 33（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ff1f49eb58ac` · [字段定义](../../DATASET.md)*
