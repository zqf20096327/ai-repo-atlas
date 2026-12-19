# xero00000/expert-streaming-engine

⭐ 31 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**让消费级 PC 联合调度 SSD/RAM/GPU 本地运行大 MoE 模型的推理引擎与桌面应用**

Expert Streaming Engine（ESE）是基于 ik_llama.cpp 与 llama.cpp 的本地推理引擎和桌面应用（ESE Studio，另有 Android 版）。它将 NVIDIA GPU、系统 RAM 与 NVMe SSD 组成三级内存层级，通过 CUDA Graph 内的两遍 Hit/Miss 重叠执行、专家流式传输、NVMe 4 KiB 槽位打包缓存、推测解码与 KV 压缩等机制，在消费级硬件上运行 26B–95B 级 MoE 模型与长上下文。提供 GGUF 模型查找、本地聊天、OpenAI 兼容 /v1/chat/completions 服务（AI Hotspot）、按模型保存的配置档，也提供 CPU-only 安装包。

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

- VRAM→Pinned RAM→NVMe 三级专家流式内存层级，含 .ese-expert-store 4 KiB NVMe 缓存
- CUDA Graph 内 MoE 两遍 Hit/Miss 重叠执行与多 GPU 动态 VRAM 分配（--auto-vram）
- TurboKV 3.0 KV 压缩，宣称 4.06 GiB KV 承载 1M token 上下文
- 桌面（Tauri）与 Android 版 ESE Studio，含模型自动发现、OpenAI 兼容局域网服务与保存配置档

## 适用场景

- 在没有大显存的消费级 PC 上本地运行大参数 MoE 模型
- 在 Android 旗舰手机上本地运行 GGUF 模型并聊天
- 通过 AI Hotspot 在局域网提供 OpenAI 兼容 API 给其他客户端调用
- 用 Mission Control HUD 监控多客户端共享前缀推理的吞吐与 KV 用量

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Expert Streaming Engine (ESE) is a local inference engine and desktop app built on `ik_llama.cpp` and `llama.cpp`. I
> L47: ESE Studio runs natively on Android (Tauri v2) with responsive mobile layouts, **Saved Per-Model Profiles** (1-tap 

## 星数曲线

```mermaid
xychart-beta
    title "xero00000/expert-streaming-engine 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 20 --> 32
    line [21, 22, 25, 26, 29, 30, 31, 31]
```

2026-11-20 21 → 2026-12-19 31（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `62240b87885a` · [字段定义](../../DATASET.md)*
