# Goekdeniz-Guelmez/JOSIE

⭐ 74 · 推送 2026-12-08 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**macOS 本地实时全双工语音与聊天助手，可操作 Apple 应用**

JOSIE 是一款 SwiftUI 与 MLX Swift 构建的 Mac 原生语音/聊天助手，将语音识别、声纹识别与语音合成全部放在 Apple Silicon 上本地运行。默认级联管线串联 Silero VAD、Qwen3-ASR、WeSpeaker、本地 Ollama 语言模型与 Qwen3-TTS，另有 9 个实验性语音到语音引擎可选。通过系统权限接入 Reminders、Calendar、Maps、Messages 执行操作，支持语音克隆、唤醒词、iPhone/Watch 连接与 MCP 工具。要求 M1 及以上芯片与 macOS 14+，语言模型需另行配置。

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

- 级联管线与 9 个实验性语音到语音引擎，其中 8 个支持全双工
- 14 个语音合成与 10 个语音识别引擎可选，含语音克隆
- 本地执行 Reminders/Calendar/Maps/Messages 操作，需逐项开启授权
- 支持 MCP 服务器、Agent 模式、Projects 文件夹读写与 OpenAI 兼容本地服务器

## 适用场景

- 在 Mac 上用语音添加提醒事项和日历事件
- 不离开设备的语音助手，语音数据不出本机
- 通过 iPhone 或 Apple Watch 连接家里的 Mac 进行通话

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L65: |**Your choice of model**|Use Ollama, Anthropic's Claude through the Messages API, OpenAI (or any compatible servic
> L77: Josie is a native Mac app built with SwiftUI and MLX Swift. Pick a call engine per call: the cascaded pipeline chai

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/JOSIE 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10"]
    y-axis "stars" 57 --> 75
    line [58, 59, 61, 62, 63, 65, 66, 68, 69, 70, 73, 74]
```

2026-11-11 58 → 2026-12-10 74（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `81e42853b43a` · [字段定义](../../DATASET.md)*
