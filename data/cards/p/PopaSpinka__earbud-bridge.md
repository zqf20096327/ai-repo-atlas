# PopaSpinka/earbud-bridge

⭐ 12 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/PopaSpinka/earbud-bridge) · [官网](https://youtu.be/ES66j9E5c4M) · 个人维护

**把 Soundcore AeroFit 2 耳机麦克风接入自建语音助手/听写的桥接工具**

通过耳机厂商应用所用的 RFCOMM 数据通道读取 AeroFit 2 耳机的麦克风音频（16 kHz mSBC），避免打开 HFP 导致音乐中断；支持“Hey Anka”唤醒词、耳机柄手势、屏幕按钮、键盘空格及 ESP32 外接按钮作为按住说话的触发方式。语音识别用本地 faster-whisper，回答由 Ollama/OpenAI 兼容服务器/webhook 生成，Piper 朗读，全程离线。提供 Assistant、Dictation、Memo 三种模式、Web UI 与 WebSocket/HTTP API。macOS 经硬件实测，Linux/Windows 尚未在硬件上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 RFCOMM 数据通道读取麦克风，音乐保持全质量播放
- 本地 Whisper 语音识别 + Ollama 本地模型 + Piper 语音合成，无账号无 API key
- 多种触发方式：唤醒词、耳机柄、屏幕/键盘、ESP32 Wi-Fi/BLE 按钮
- 提供 WebSocket/HTTP API 与可复用核心模块（协议帧、mSBC 解码、断句检测）

## 适用场景

- 用自己的本地 AI 助手替代厂商内置语音助手
- 戴耳机边听音乐边语音听写/速记备忘
- 自制 ESP32 实体按钮做按住说话（push-to-talk）

## 场景标签

`语音 Agent` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Use the microphone of **Soundcore AeroFit 2 AI** earbuds with your own software: talk to your own AI
> L27: |**Assistant**|voice → text → your assistant → the answer is spoken in the earbuds|
> L262: - **Speech to text:** faster-whisper with voice

## 星数曲线

```mermaid
xychart-beta
    title "PopaSpinka/earbud-bridge 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 13
    line [3, 4, 5, 6, 7, 8, 9, 11, 12, 12]
```

2026-12-16 3 → 2027-01-01 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `2152ac858781` · [字段定义](../../DATASET.md)*
