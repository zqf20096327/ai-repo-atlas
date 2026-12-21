# thehwang/Scripta

⭐ 19 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/thehwang/Scripta) · [官网](https://dev.to/thehwang/building-a-100-local-meeting-transcription-app-for-macos-with-whispercpp-and-screencapturekit-33m7) · 个人维护

**macOS 本地双通道会议转录与 AI 摘要应用，100% 离线运行**

原生 macOS 应用，录制会议时同时采集麦克风与系统音频并实时转录：麦克风通道用 whisper.cpp（Metal 加速），系统音频通道用 Apple SFSpeechRecognizer，摘要与问答通过 Ollama 本地 LLM 生成。提供定时录制、实时双语翻译（macOS 15+）、悬浮字幕模式、会议历史搜索，以及供 Agent 安装的 headless CLI。安装脚本会自动装 Ollama 并拉取默认模型；首次使用需下载模型，转录/摘要均在本地完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双通道实时转录：whisper.cpp（麦克风）+ Apple 本地语音识别（系统音频）
- 本地 AI 摘要与 Ask AI 问答面板，支持 Qwen 2.5 / Gemma 4 模型一键拉取
- 定时自动录制、会话按标题存档，支持 10+ 种语言
- v3.4.12 提供 scripta-cli 与 Agent 技能包，支持无 GUI 安装

## 适用场景

- 本地录音并自动生成会议纪要和行动项
- 对历史会议记录用自然语言提问检索要点
- 会议中实时显示双语字幕/翻译
- 让 Agent 通过 CLI 安装转录与 Whisper 模型能力

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L55: Scripta is a native macOS app that captures **both your microphone and system audio** during meetings, transcribes 
> L57: - **Mic** transcription powered by whisper.cpp (Metal-accelerated, on-device)
> L79: - Local AI summaries powered by Ollama

## 星数曲线

```mermaid
xychart-beta
    title "thehwang/Scripta 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-22 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `740464fded89` · [字段定义](../../DATASET.md)*
