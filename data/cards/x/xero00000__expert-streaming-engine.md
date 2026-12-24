# xero00000/expert-streaming-engine

⭐ 33 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**让消费级 PC/安卓手机本地运行更大 MoE 模型的推理引擎与桌面应用**

ESE 是基于 ik_llama.cpp 与 llama.cpp 构建的本地推理引擎和桌面应用（ESE Studio），将 NVIDIA GPU、系统内存与 NVMe SSD 组织为统一的多级显存层次（VRAM/固定内存/io_uring NVMe 三级专家流式执行），支持 26B–56 GiB MoE 模型与最高 1M token 上下文；提供 TurboKV KV 压缩、推测解码 2.0、CUDA Graph 执行路径、多 GPU 协同（--auto-vram）与 NVMe 专家缓存（.ese-expert-store）；另有 Tauri v2 的 Android 端移动版与 OpenAI 兼容 /v1/chat/completions 服务器；提供 CPU-only 软件包与 MIT 许可。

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

- 三级专家流式执行：VRAM→固定内存→io_uring O_DIRECT NVMe
- TurboKV 压缩支持 1M token 上下文（4.06 GiB KV）
- 桌面与 Android（Tauri v2）双端应用，Android 端提供 LAN 可连的 OpenAI 兼容服务器
- 多 GPU 弹性 VRAM 分配（--auto-vram）与 CPU-only 软件包

## 适用场景

- 在只有 10–16 GB 显存的消费级显卡上运行大型 MoE 模型
- 在 Android 旗舰手机上本地运行并流式加载 GGUF 模型
- 通过 ESE Studio 管理模型档案并进行本地对话
- 在多 GPU 工作站上分配超大模型权重与 KV 缓存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: ESE — Bigger AI. The PC you already own. Put your SSD, RAM and GPU to work together.
> L7: Expert Streaming Engine (ESE) is a local inference engine and desktop app built on `ik_llama.cpp` and `llama.cpp`. I
> L47: ESE Studio runs natively on Android (Tauri v2) with responsive mobile layouts, **Saved Per-Model Profiles** (1-tap 

## 星数曲线

```mermaid
xychart-beta
    title "xero00000/expert-streaming-engine 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 20 --> 34
    line [21, 22, 25, 26, 29, 30, 31, 33, 33]
```

2026-11-25 21 → 2026-12-24 33（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f89d6c8555a0` · [字段定义](../../DATASET.md)*
