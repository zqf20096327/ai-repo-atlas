# Goekdeniz-Guelmez/JOSIE

⭐ 78 · 推送 2026-12-17 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**macOS 本地全双工语音助手：听声辨人并操作 Apple 应用**

基于 SwiftUI 与 MLX Swift 的原生 Mac 应用，提供语音与聊天双模式。语音链路在本地运行：VAD/轮次检测（Silero VAD、Smart Turn）、语音识别（默认 Qwen3-ASR，共 11 种引擎）、声纹识别（WeSpeaker）、语言模型（默认 Ollama 上的 qwen3.5:0.8b，可换 Claude/OpenAI 兼容服务/Apple Intelligence）、语音合成（默认 Qwen3-TTS，共 15 种引擎，支持声音克隆）。除语言模型外均在 Apple Silicon 上运行；另提供 10 个实验性单模型语音到语音引擎。可操作提醒事项、日历、地图、信息（草稿需用户点击发送），支持 MCP 工具、Agent 模式与项目文件夹操作。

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

- 级联管线与 10 个实验性全双工/半双工 speech-to-speech 引擎可选
- 15 种 TTS 引擎（含声音克隆/声音描述）与 11 种 ASR 引擎
- 通过 Reminders/Calendar/Maps/Messages 实际执行操作，逐项需授权
- 支持 MCP 服务器、Agent 模式、项目文件夹读写与命令执行

## 适用场景

- 在 Mac 上全双工语音对话并让助手添加提醒和日历事件
- 用 Apple Watch 通过麦克风直接呼叫 Mac 上的助手
- 本地运行语音识别与合成，语音数据不出设备
- 语音控制项目文件夹中的代码修改并后台执行

## 场景标签

`语音 Agent` `AI 助手` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L77: Josie is a native Mac app built with SwiftUI and MLX Swift. Pick a call engine per call: the cascaded pipeline chai

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/JOSIE 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 61 --> 79
    line [62, 63, 65, 66, 68, 69, 70, 73, 74, 77, 78, 78]
```

2026-11-19 62 → 2026-12-18 78（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `03bb4eeb1e0e` · [字段定义](../../DATASET.md)*
