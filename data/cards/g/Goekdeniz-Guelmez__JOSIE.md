# Goekdeniz-Guelmez/JOSIE

⭐ 73 · 推送 2026-12-04 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**macOS 本地实时全双工语音助手，操作提醒日历地图短信**

面向 Mac 用户的语音与聊天助手：本地级联管线串联 VAD（Silero）、语音识别（默认 Qwen3-ASR）、声纹识别（WeSpeaker/MLX）、语言模型（默认 Ollama 本地 qwen3.5:0.8b）与语音合成（默认 Qwen3-TTS），另有 9 个实验性语音到语音引擎。可写 Reminders/Calendar/Maps/Messages（发送需用户确认），支持语音克隆、唤醒词、MCP、Agent 模式，提供本地 OpenAI 兼容 API。限制：仅 Apple Silicon M1+ / macOS 14+，且按 L17 声明 2026 年 12 月 1 日前无安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 级联管线+9 个实验性全双工语音到语音引擎可选
- 14 个语音合成引擎与 10 个语音识别引擎均在 Mac 本地运行
- 可操作 Reminders/Calendar/Maps/Messages，每项默认关闭需授权
- 语音克隆、声纹区分说话人、可选 OpenAI 兼容本地 API

## 适用场景

- 在 Mac 上用语音添加提醒、查日程、查地点、起草短信
- 通过本地 Ollama 模型离线使用语音助手
- 用 iPhone/Watch 连接 Mac 作为通话服务器

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L71: Josie is a native Mac app built with SwiftUI and MLX Swift. Pick a call engine per call: the cascaded pipeline chai
> L78: - **The brain:** a language model in Ollama on your Mac (`qwen3.5:0.8b` by default), with up to 5 tool rounds per t

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/JOSIE 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 57 --> 74
    line [58, 59, 61, 62, 63, 65, 66, 68, 69, 70, 73]
```

2026-11-08 58 → 2026-12-06 73（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `67f31c4c3ee3` · [字段定义](../../DATASET.md)*
