# xero00000/expert-streaming-engine

⭐ 33 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**让消费级 PC/安卓手机本地运行大 MoE 模型的推理引擎与桌面应用**

Expert Streaming Engine (ESE) 是基于 ik_llama.cpp 与 llama.cpp 的本地推理引擎和桌面应用（ESE Studio），把 NVIDIA GPU、系统内存与 NVMe SSD 组织为分层内存层级，以专家流式执行支持在消费级硬件上运行 26B–95B 级 MoE 模型与 1M token 上下文；提供 Android（Tauri v2）版本、OpenAI 兼容 /v1/chat/completions 局域网服务器、每模型配置档案、CPU-only 包以及 GGUF 模型的发现与下载入口。MIT 许可，发布于 GitHub Releases。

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

- 基于 ik_llama.cpp/llama.cpp，VRAM/RAM/NVMe 三级专家流式执行
- ESE Studio 桌面与 Android 版，支持模型自动发现与每模型配置档案
- 提供 OpenAI 格式 /v1/chat/completions 局域网服务器（AI Hotspot）
- 提供 CPU-only 包与 Mobile GGUF 下载（Hugging Face）

## 适用场景

- 在没有大显存的消费级 PC 上本地运行大参数 MoE 模型
- 在安卓旗舰手机上本地对话并经局域网提供 OpenAI 兼容接口
- 需要 128K–1M 长上下文的本地推理
- 多 GPU 环境下分配 VRAM 运行模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Expert Streaming Engine (ESE) is a local inference engine and desktop app built on `ik_llama.cpp` and `llama.cpp`. I
> L51: ESE Studio runs natively on Android (Tauri v2) with responsive mobile layouts, **Saved Per-Model Profiles** (1-tap 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ce19d2851f5a` · [字段定义](../../DATASET.md)*
