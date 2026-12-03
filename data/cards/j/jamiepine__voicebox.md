# jamiepine/voicebox

⭐ 61,679 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/jamiepine/voicebox) · [官网](https://voicebox.sh) · 个人维护

**本地运行的 AI 语音工作室：克隆声音、生成语音、全局听写**

本地优先的桌面语音应用，整合 9 个 TTS 引擎（Qwen3-TTS、Kokoro、Chatterbox 等）与 Whisper 转写，提供零样本声音克隆、23 种语言语音生成、8 种后处理音效、全局热键听写与多轨 Stories 编辑器。内置 OpenAI 兼容 REST API 与 MCP server，可让 MCP agent 调用语音输出。基于 Tauri (Rust) 构建，macOS/Windows 提供安装包，Linux 需源码构建，支持 Docker 部署；模型与语音数据不离开本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 11.3 天,年发版 25,96 位贡献者
- 涨星:近 1 天 **+208**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 9 个可切换的 TTS 引擎，支持零样本声音克隆与 50+ 预设音色
- 全局听写热键 + Whisper STT，转录可经本地 LLM 清洗润色
- OpenAI 兼容 API（/v1/audio/speech）与内置 MCP server，供 agent 集成语音
- 自动分块与交叉淡化实现不限长度生成，Stories 多轨时间线编辑

## 适用场景

- 用几秒参考音频克隆自己的声音并生成多语言配音
- 在任意应用中按键说话、自动转写粘贴文字
- 为播客和有声书做多音轨制作并导出 M4B 章节
- 给 Claude Code、Cursor 等 MCP agent 配置自定义语音输出

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L73: Voicebox is a **local-first AI voice studio** — a free and open-source alternative to **ElevenLabs** and **WisprFlo
> L78: - **9 TTS engines** — Qwen3-TTS, Qwen CustomVoice, Qwen VoiceDesign, LuxTTS, Chatterbox Multilingual, Chatterbox Tu
> L213: Voicebox runs OpenAI Whisper for transcription — the same model that backs dictation, the Captures tab, and the `/

## 星数曲线

```mermaid
xychart-beta
    title "jamiepine/voicebox 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 58121 --> 62002
    line [59062, 59127, 59198, 58444, 60118, 60381, 60455, 60520, 60576, 60629, 60698, 60765, 60824, 60896, 60953, 60984, 61083, 61145, 61215, 61315, 61349, 61405, 61443, 61511, 61619, 61679]
```

2026-10-31 59,062 → 2026-12-03 61,679（+2,617）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `1f6cddcca96f` · [字段定义](../../DATASET.md)*
