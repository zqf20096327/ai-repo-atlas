# Goekdeniz-Guelmez/JOSIE

⭐ 73 · 推送 2026-12-06 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**macOS 本地全双工语音助手：听声识人并操作 Apple 应用**

JOSIE 是运行于 Apple Silicon Mac 的原生语音与聊天助手，采用 SwiftUI 与 MLX Swift 构建。提供级联管线（Silero VAD、Qwen3-ASR、WeSpeaker 声纹识别、本地语言模型、Qwen3-TTS）与九个实验性语音到语音原生引擎，支持打断、唤醒词与语音克隆。可操作提醒事项、日历、地图和信息（需用户确认发送），语言模型可经 Ollama 本地运行、Anthropic Messages API 或 OpenAI 兼容服务接入。需 macOS 14 及以上，M1 或更新芯片。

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

- 级联管线加九个原生语音到语音引擎，八个支持全双工
- 声纹识别区分说话人，三句短语学习用户声音
- 语音克隆/语音设计与 14 个语音合成、10 个识别引擎可选
- 本地 API 提供 /v1/realtime 与 OpenAI 兼容服务器

## 适用场景

- 语音创建提醒事项、日历事件和查找地点
- 全离线环境下在 Mac 上进行语音对话
- 通过 iPhone/Watch 远程连接 Mac 发起通话
- 导出通话记录作为微调训练数据

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L75: Josie is a native Mac app built with SwiftUI and MLX Swift. Pick a call engine per call: the cascaded pipeline chai

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/JOSIE 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 57 --> 74
    line [58, 59, 61, 62, 63, 65, 66, 68, 69, 70, 73, 73]
```

2026-11-08 58 → 2026-12-07 73（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `38d01e15d0e9` · [字段定义](../../DATASET.md)*
