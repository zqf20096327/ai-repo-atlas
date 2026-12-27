# xero00000/expert-streaming-engine

⭐ 36 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/xero00000/expert-streaming-engine) · [官网](https://github.com/xero00000/expert-streaming-engine/releases/latest) · 个人维护

**在消费级 PC/Android 上本地运行大型 MoE 模型的推理引擎与桌面应用**

基于 ik_llama.cpp 与 llama.cpp 的本地推理引擎与桌面应用（ESE Studio，Tauri 构建），面向在消费级硬件上运行 26B–95B MoE 模型的用户。核心机制是把 NVIDIA GPU 显存、系统内存与 NVMe SSD 组成三级分层存储，通过专家流式加载、CUDA Graph、KV 压缩与推测解码等方式承载至 1M token 上下文；提供 Windows/Linux 桌面版与 Android 版，含模型发现、本地聊天与 OpenAI 兼容 HTTP 服务，另有 CPU-only 软件包。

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

- SSD/RAM/GPU 三级专家流式执行，支持 1M token KV 上下文（turbo3_tcq 压缩）
- 桌面端与 Android 端 ESE Studio，支持模型自动发现与保存配置档
- 提供 OpenAI 兼容 /v1/chat/completions 局域网服务（AI Hotspot）
- 附带本地 MoE 训练器 ese-moe-trainer 与离线 DWQ 校准脚本

## 适用场景

- 在 10–16 GB 显存的消费级 PC 上本地运行大型 MoE 模型
- 通过局域网 OpenAI 兼容接口从其他设备访问本地模型
- 在 Android 旗舰手机上本地运行量化 GGUF 模型并聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Expert Streaming Engine (ESE) is a local inference engine and desktop app built on `ik_llama.cpp` and `llama.cpp`. I
> L53: ESE Studio runs natively on Android (Tauri v2) with responsive mobile layouts, **Saved Per-Model Profiles** (1-tap 
> L24: License: MIT

## 星数曲线

```mermaid
xychart-beta
    title "xero00000/expert-streaming-engine 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 20 --> 37
    line [21, 22, 25, 26, 29, 30, 31, 33, 35, 36]
```

2026-11-28 21 → 2026-12-27 36（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4b296f6b8102` · [字段定义](../../DATASET.md)*
