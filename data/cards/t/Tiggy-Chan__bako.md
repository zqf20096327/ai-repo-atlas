# Tiggy-Chan/bako

⭐ 92 · Kotlin · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Tiggy-Chan/bako) · [官网](https://bako.run) · 组织维护 · 中文 README

**Android 离线多模态 AI 工作台：本地 Agent 编排 8 类模态**

面向 Android（arm64-v8a，Android 9+）的本地多模态 AI 工作台，以一个自主 Agent 为中心规划多步工具循环，编排聊天、决策、图像生成/超分/抠图、音乐、视频、TTS、ASR、OCR 等 8 类本地模态，并提供沙盒代码工作台、Streamable HTTP MCP 服务器、LAN/NFC 设备间算力共享。所有推理在设备上完成，下载权重后可飞行模式运行；核心为 C++17 运行时，含 macOS Metal 桌面 MVP 与 iOS 骨架；许可为 PolyForm-Noncommercial-1.0.0，另有 community 与 playStore 双发行版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个本地 Agent 通过 17 个本地工具编排 8 类离线模态
- Qualcomm Hexagon HTP NPU 加速覆盖聊天、OCR、视频、图像生成等模态
- Streamable HTTP MCP 服务器（POST /mcp）与 OpenAI/Anthropic 兼容本地 API
- mDNS/NFC/QR 零配置设备间算力共享与可撤销配对令牌

## 适用场景

- 在无网络环境下在手机上运行聊天、生图、语音转写等多模态 AI
- 通过 MCP 把本机模态暴露给外部 MCP 客户端调用
- 在多台 Android 设备间共享推理算力
- 本地生成音乐并导出 ABC/MIDI 到 DAW

## 场景标签

`多模态` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L21: **Bako** *(formerly Omni Pocket)* is an **Agent-First, 8-modality on-device AI studio** built for Android. Instead 
> L129: |**Chat & Live Voice**|Built-in **Nanbeige4.3-3B** (Hexagon NPU default), **Qwen4-35B-A3B** (1M ctx + Vision + HTP
> L15:  License PolyForm-Noncommercial-1.0.0

## 星数曲线

```mermaid
xychart-beta
    title "Tiggy-Chan/bako 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 93
    line [80, 83, 84, 85, 88, 89, 92]
```

2026-12-18 80 → 2026-12-26 92（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `495daccf067b` · [字段定义](../../DATASET.md)*
