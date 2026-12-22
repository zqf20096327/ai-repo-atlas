# Goekdeniz-Guelmez/JOSIE

⭐ 78 · 推送 2026-12-21 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**macOS 本地全双工语音助手，本地运行并执行操作**

面向 Apple Silicon Mac 的语音与文字助手：语音监听、说话人识别、ASR、TTS 与全双工语音引擎全部在本地运行，默认通过本机 Ollama 的语言模型执行工具调用，接入提醒事项、日历、地图与信息四类 Apple 应用完成实际操作。提供 13 个可切换的对话引擎（1 个级联管线 + 12 个原生 speech-to-speech 模型）、15 种语音合成与 11 种语音识别引擎，支持声纹区分、唤醒词、iPhone/Watch 联动、MCP 与项目文件操作。安装方式为 Releases 下载 DMG；仅支持 macOS 14+ 与 M1 及以上芯片。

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

- 13 个对话引擎：级联管线加 12 个本地 speech-to-speech 模型
- 语音、识别与合成在 Mac 本地运行，无账户
- 直接操作 Reminders/Calendar/Maps/Messages，逐项授权开关
- 支持声纹识别、语音克隆、唤醒词与 iPhone/Apple Watch 联动

## 适用场景

- 在 Mac 上通过语音添加提醒事项和日历事件
- 不开账户的本地语音问答与全双工对话
- 让助手读写本地项目文件夹并执行命令
- 用 Apple Watch 或 iPhone 远程发起对 Mac 的通话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L65: |**Your choice of model**|Use Ollama, Anthropic's Claude through the Messages API, OpenAI (or any compatible servic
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6c51fc938ee0` · [字段定义](../../DATASET.md)*
