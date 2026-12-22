# Goekdeniz-Guelmez/JOSIE

⭐ 78 · 推送 2026-12-21 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**macOS 本地实时全双工语音与聊天助手，可操作 Apple 应用**

面向 Apple Silicon Mac 用户的开源语音助手应用，提供 DMG 安装包。默认采用级联管线：Silero VAD 与 Smart Turn 判断说话状态，Qwen3-ASR 识别、WeSpeaker 声纹区分、Ollama 本地语言模型执行工具、Qwen3-TTS 合成语音；另有 11 个实验性语音到语音引擎，其中多数支持全双工。可操作提醒事项、日历、地图、信息，支持语音克隆、唤醒词、MCP、项目文件编辑，并暴露 OpenAI 兼容服务器。限制：需 M1 及以上芯片、macOS 14+，除语言模型外均可离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 级联管线与 11 个语音到语音引擎可选，10 个支持全双工
- 15 个语音合成与 11 个语音识别引擎，含语音克隆
- 操作 Reminders/Calendar/Maps/Messages，每项默认关闭需授权
- 提供 OpenAI 兼容本地服务器，可从其他应用调用管线

## 适用场景

- 语音控制 Mac 上的提醒事项、日历与信息
- 全双工实时通话，可随时打断助手
- 在通话中让助手读写本地项目文件夹并运行命令
- 多说话人场景下按声纹区分对话者

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L45: **Six minutes. One call. No cuts.** A real session on a MacBook Pro M4 Pro, with Qwen3 speech recognition and synth
> L77: Josie is a native Mac app built with SwiftUI and MLX Swift. Pick a call engine per call: the cascaded pipeline chai

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/JOSIE 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-22"]
    y-axis "stars" 62 --> 79
    line [63, 65, 66, 68, 69, 70, 73, 74, 77, 78, 78]
```

2026-11-23 63 → 2026-12-22 78（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `593e3ddb06f1` · [字段定义](../../DATASET.md)*
