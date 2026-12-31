# U-C4N/U-transkript

⭐ 14 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/U-C4N/U-transkript) · [官网](https://www.uc4n.com) · 个人维护

**供开发者用的 YouTube 字幕提取与 AI 翻译库及 MCP 服务器**

零依赖的 Python 库（Python 3.11+），可获取任意视频、播放列表或频道的字幕，输出 SRT/WebVTT/JSON/TXT 等格式，并提供 youtube-transcript-api 的兼容导入路径。AI 翻译通过各家官方 SDK 与用户自有 API key 调用，保留时间轴并支持双语字幕；另提供视频/音频下载（可并行、可续传）与 MCP 服务器（8 个工具）供 Claude、Codex 等 AI 助手调用，附 Chrome 扩展。扩展未上架商店，需从仓库克隆加载；.mp3 转换需 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 零依赖 Python 库，支持视频/播放列表/频道的多语言字幕获取（SRT/WebVTT/JSON/TXT）
- AI 翻译保留时间轴，通过官方 SDK 与自有 API key 接入多家服务商，支持双语字幕
- 提供 MCP 服务器（8 个工具），AI 助手可直接下载视频或翻译字幕，无需 API key
- Chrome 扩展可在 YouTube 播放器上显示翻译字幕并保存为 .srt

## 适用场景

- 批量提取 YouTube 视频的字幕并存为多格式文件
- 将字幕翻译成 61 种语言并生成双语字幕
- 让 Claude/Codex 等 AI 助手通过 MCP 下载视频或翻译字幕
- 观看 YouTube 视频时在播放器上叠加翻译字幕

## 场景标签

 · 领域:开发者工具/媒体字幕处理

## 证据(README 行号)

> L7:  YouTube transcripts, AI translation and downloads for Python — with zero dependencies.
> L20: - **Transcripts** of any video, playlist or channel: every language, written by people or
> L22: - **AI translation** that keeps every timing (Claude, Gemini, Grok, OpenAI and compatible

## 星数曲线

```mermaid
xychart-beta
    title "U-C4N/U-transkript 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d2a31409fed1` · [字段定义](../../DATASET.md)*
