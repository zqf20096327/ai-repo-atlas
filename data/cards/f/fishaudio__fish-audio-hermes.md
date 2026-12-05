# fishaudio/fish-audio-hermes

⭐ 362 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/fishaudio/fish-audio-hermes) · [官网](https://fish.audio) · 组织维护

**让 Hermes agent 说话与听写的 Fish Audio 官方语音插件**

Fish Audio 官方维护的 Hermes Agent 插件，为 Hermes CLI、消息应用与 Desktop 用户提供语音能力：支持 80+ 语言的表达式 TTS（情绪/语气标签、多说话人对话、自定义发音）、语音克隆与语音设计、语音库检索、实时听写与带说话人/时间戳/SRT 字幕的转写。通过 `hermes plugins install` 安装，需 Fish Audio API key，合成与转写按量计费；提供斜杠命令、脚本化 CLI 与 agent 工具集（fish_audio）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 表达式 TTS：情绪/语气标签、多说话人、drama-3 词级指令与自定义发音词典
- 语音克隆与语音设计，删除等操作经 Hermes 审批门
- 语音转写支持说话人分离、时间戳与 SRT 字幕；听写为实时逐词字幕
- 斜杠命令与脚本化 CLI（--json、--out），流式语音回复

## 适用场景

- 给 Hermes agent 加上语音回复与朗读能力
- 在聊天中让 agent 设计或克隆声音并试听
- 转写会议音频并生成带说话人与字幕的文稿
- 定时生成语音晨报（配合 Hermes cron）

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: **Your Hermes agent speaks and listens with Fish Audio: expressive voices in 80+ languages, voice design, live dicta
> L7: The official Fish Audio plugin for Hermes Agent,
> L63: |**Expressive speech**|Fish Audio S3 and S2 models follow emotion and delivery cues such as `[excited]`, `[whisperi
> L68: |**Speech-to-text**|Voice notes use `transcribe-1-pro`. Live dictation uses native realtime (Preview) for word-by-w

## 星数曲线

```mermaid
xychart-beta
    title "fishaudio/fish-audio-hermes 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 32 --> 394
    line [63, 62, 64, 65, 64, 65, 364, 362, 362]
```

2026-11-20 63 → 2026-12-05 362（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4f25d096b9d4` · [字段定义](../../DATASET.md)*
