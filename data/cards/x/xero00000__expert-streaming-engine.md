# xero00000/expert-streaming-engine

⭐ 33 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**消费级PC/安卓本地运行大型MoE模型的推理引擎与桌面应用**

Expert Streaming Engine 基于 ik_llama.cpp 与 llama.cpp 构建的本地推理引擎及桌面应用（ESE Studio），将 NVIDIA GPU、系统内存与 NVMe SSD 组织为分层显存体系：VRAM L1、Pinned RAM L2、io_uring NVMe L3 三层专家流式执行，配合 CUDA Graph、KV 压缩（TurboKV/FlashKV）、推测解码与 NVMe 专家缓存等机制，支持在消费级硬件上运行 26B–95B 级 MoE 模型与最长 1M token 上下文；另提供 Android 版 ESE Studio 及 CPU-only 包。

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

- 三层专家流式执行（VRAM/RAM/NVMe）支持在消费级硬件运行 26B–95B MoE 模型
- TurboKV/FlashKV KV 压缩，单卡 10 GB VRAM 支持 1M token 上下文
- 提供 ESE Studio 桌面应用与 Android 移动版，含 OpenAI 兼容 /v1/chat/completions 本地服务
- 配套 MoE 训练器 ese-moe-trainer 与 INT4 RL 工具 zerodrift-intrl

## 适用场景

- 在单张消费级显卡的 PC 上本地运行大参数 MoE 模型对话
- 在安卓旗舰手机上本地运行 GGUF 模型
- 通过局域网 OpenAI 兼容接口为本地应用提供模型服务

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Expert Streaming Engine (ESE) is a local inference engine and desktop app built on `ik_llama.cpp` and `llama.cpp`. I
> L51: ESE Studio runs natively on Android (Tauri v2) with responsive mobile layouts, **Saved Per-Model Profiles** (1-tap 

## 星数曲线

```mermaid
xychart-beta
    title "xero00000/expert-streaming-engine 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 20 --> 34
    line [21, 22, 25, 26, 29, 30, 31, 33, 33]
```

2026-11-26 21 → 2026-12-25 33（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `16af5e000570` · [字段定义](../../DATASET.md)*
