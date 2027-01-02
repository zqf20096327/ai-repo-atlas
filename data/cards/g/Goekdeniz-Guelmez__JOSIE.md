# Goekdeniz-Guelmez/JOSIE

⭐ 79 · 推送 2027-01-01 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**Mac 本地实时全双工语音助手，可操作提醒/日历等 Apple 应用**

JOSIE 是基于 SwiftUI 与 MLX Swift 的 macOS 原生语音与聊天助手，语音识别、声纹区分与语音合成均在 Apple Silicon 本地运行。默认级联流水线：Silero VAD 与 Smart Turn v3 判断说话起止、Qwen3-ASR 听写、WeSpeaker 识别说话人、Ollama 本地语言模型执行工具调用（每轮最多 5 轮）、Qwen3-TTS 合成，另提供 13 个实验性语音到语音引擎（12 个全双工）。可操作 Reminders、Calendar、Maps、Messages（发送需用户确认），支持唤醒词、语音克隆、iPhone/Watch 连接与 OpenAI 兼容本地 API。要求 M1 及以上芯片与 macOS 14+，从 Releases 下载 DMG 安装。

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

- 14 种对话引擎可选：级联流水线加 13 个原生 speech-to-speech 引擎，12 个全双工
- 本地运行：听、识别、合成均在 Apple Silicon 上，支持语音克隆与说话人区分
- 操作 Reminders/Calendar/Maps/Messages，逐项授权、发送需确认
- 支持 Ollama、Anthropic Claude、OpenAI 兼容服务或 Apple Intelligence 作为语言模型

## 适用场景

- 不碰键盘，语音让 Mac 添加提醒、查日程、找地点
- 同一对话在语音与文字之间切换并保留全部历史
- 在通话中让助手读取、编辑本地项目文件夹里的代码

## 场景标签

`语音 Agent` `语音合成` `语音识别` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L74: Josie is a native Mac app built with SwiftUI and MLX Swift. Pick a call engine per call: the cascaded pipeline chai

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/JOSIE 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-31", "2027-01-02"]
    y-axis "stars" 68 --> 80
    line [69, 70, 73, 74, 77, 78, 79, 79]
```

2026-12-04 69 → 2027-01-02 79（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9b692cf6b2ec` · [字段定义](../../DATASET.md)*
