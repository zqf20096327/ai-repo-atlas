# brittain9/speech-kit-obsidian-plugin

⭐ 35 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/brittain9/speech-kit-obsidian-plugin) · [官网](https://obsidian.md/plugins?id=local-dictation) · 个人维护

**为 Obsidian 用户提供本地离线的语音转写、翻译与朗读工具**

一款 Obsidian 社区插件，配 Rust 原生 sidecar，功能包括：流式实时听写、会议与系统音频采集（带说话人标签与时间戳）、本地转写音视频文件、导入 YouTube 字幕、本地翻译（Firefox Translations 96 个英锚方向或 Tencent HY-MT 2）、以及本地语音朗读。核心功能安装模型后完全离线运行，无需账号、API key 或订阅；另提供 16 个可选 AI 预设（清理/摘要/提取行动项），由本地 Ollama 或用户配置的远程提供方驱动。仅支持桌面端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时流式听写与批量转写，支持 MP3/WAV/MP4 等多种媒体格式
- 模型安装后听写、转写、翻译、朗读均离线运行，音频不上传
- 可选 AI 预设由本地 Ollama 或用户自配的远程提供方驱动
- 多模型家族可选：Moonshine、Whisper、Qwen3 ASR、Pocket TTS 等

## 适用场景

- 在 Obsidian 笔记中直接语音听写并生成 Markdown
- 会议录音转写并附加说话人标签与时间戳
- 本地转写音视频文件或导入 YouTube 字幕到笔记
- 在无网络、无云服务环境下完成翻译与朗读

## 场景标签

`语音合成` `知识库管理` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L3: **Local-first speech and language tools for Obsidian.** Dictate live into Markdown, capture meetings, transcribe aud
> L11: - **Live dictation:** Streaming speech appears and revises in place as you speak, landing as Markdown at your curso
> L66: Speech Kit supports desktop Obsidian on macOS, Windows, and Linux. Mobile Obsidian is not supported.

## 星数曲线

```mermaid
xychart-beta
    title "brittain9/speech-kit-obsidian-plugin 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-23", "2026-12-03", "2026-12-06", "2026-12-11"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 32, 33, 34, 35, 35]
```

2026-11-12 28 → 2026-12-11 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0f19b7cd003a` · [字段定义](../../DATASET.md)*
