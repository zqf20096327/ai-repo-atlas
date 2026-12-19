# Goekdeniz-Guelmez/JOSIE

⭐ 78 · 推送 2026-12-19 · [GitHub](https://github.com/Goekdeniz-Guelmez/JOSIE) · [官网](https://goekdeniz-guelmez.github.io/JOSIE/) · 个人维护

**给 Mac 用户一个本地实时全双工语音助手**

面向 macOS（Apple Silicon）的语音与聊天助手应用：语音识别、声纹区分、语音合成均在本机运行，默认级联管线串联 VAD、ASR、说话人识别、本地语言模型（Ollama）与 TTS，另提供 11 个实验性 speech-to-speech 引擎。可操作 Apple 提醒事项、日历、地图与信息草稿（需用户点发送），支持唤醒词、语音克隆、MCP 服务器接入与项目文件夹读写。通过 Releases 提供 DMG 安装包；EdgeIn-Omni 引擎权重仅限非商业用途。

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

- 级联管线 + 11 个原生全双工 speech-to-speech 引擎可选
- 本机声纹识别（WeSpeaker/MLX）区分说话人并生成人物卡
- 接入 Apple 提醒事项/日历/地图/信息并执行真实操作
- 语音克隆、语音设计与 15 个语音合成引擎

## 适用场景

- 在 Mac 上用语音直接添加提醒事项和日历事件
- 开会或双手忙碌时用唤醒词与助手对话
- iPhone/Apple Watch 远程连到 Mac 发起通话
- 把通话录音导出为 OpenAI 微调数据

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  A voice and chat assistant that listens, knows who's speaking, talks back with a natural voice, and takes real acti
> L55: |**Native call engines**|Eleven experimental speech-to-speech engines: LFM3, Nemotron VoiceChat, Moshi, Realtime Ve

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/JOSIE 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19"]
    y-axis "stars" 61 --> 79
    line [62, 63, 65, 66, 68, 69, 70, 73, 74, 77, 78, 78]
```

2026-11-20 62 → 2026-12-19 78（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `509cdf4ba41a` · [字段定义](../../DATASET.md)*
