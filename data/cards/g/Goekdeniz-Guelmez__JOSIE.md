# Goekdeniz-Guelmez/JOSIE

⭐ 78 · 推送 2026-12-27 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**macOS 本地实时全双工语音助手，可操作提醒/日历/地图/信息**

基于 SwiftUI 与 MLX Swift 构建的 macOS 原生语音与聊天助手：默认级联管线包含 VAD、语音识别、声纹识别、本地语言模型与语音合成，另提供 13 个实验性语音到语音引擎（其中 12 个支持全双工）。语音、识别与合成均在 Apple Silicon 上本地运行，语言模型可选 Ollama 本地运行或接入 Claude/OpenAI。支持声纹区分、语音克隆、唤醒词、iPhone/Apple Watch 连接，并通过 Apple tools 与 MCP 服务器执行工具调用。要求 Apple Silicon（M1 以上）与 macOS 14 以上，无需账号。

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

- 14 种对话引擎可选：级联管线加 13 个原生语音到语音引擎
- 15 个语音合成与 11 个语音识别引擎，支持声纹识别与语音克隆
- 通过 Apple tools 添加提醒、日历事件、地图查找与信息草稿
- 本地 API 提供 /v1/realtime 接口，支持 MCP 服务器接入

## 适用场景

- 用语音在 Mac 上添加提醒和日历事件、查询地点
- 本地离线环境下进行全双工语音对话
- 多说话人场景下按声纹区分并记忆人物信息
- 从 iPhone/Apple Watch 发起连接到 Mac 的通话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L65: |**Your choice of model**|Use Ollama, Anthropic's Claude through the Messages API, OpenAI (or any compatible servic
> L77: Josie is a native Mac app built with SwiftUI and MLX Swift. Pick a call engine per call: the cascaded pipeline chai

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/JOSIE 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-30"]
    y-axis "stars" 65 --> 79
    line [66, 68, 69, 70, 73, 74, 77, 78, 78]
```

2026-12-01 66 → 2026-12-30 78（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `57defb51211c` · [字段定义](../../DATASET.md)*
