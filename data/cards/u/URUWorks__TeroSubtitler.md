# URUWorks/TeroSubtitler

⭐ 476 · Pascal · MPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/URUWorks/TeroSubtitler) · [官网](https://uruworks.net) · 组织维护

**开源跨平台字幕编辑软件，含自动转录与翻译**

面向 Windows、macOS 和 Linux 的开源免费字幕编辑软件。功能覆盖 45+ 字幕格式的编辑与批量转换、SMPTE 与 Media 两种编辑模式、翻译记忆与术语库、波形时间线与内置镜头变化检测、配音、文字转语音导出音频、Blu-ray SUP 导入导出等。AI 相关能力以外部引擎接入：whisper.cpp/Faster-Whisper 自动语音转字幕、Google Translate 自动翻译、ElevenLabs TTS 配音。官方发布 Windows 安装包/便携版与 macOS、Linux 构建版本，也可按文档用 Lazarus/FPC 从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 45+ 字幕格式（SubRip、WebVTT、ASS、TTML、EBU STL、Netflix TT 等）
- 接入 whisper.cpp/Faster-Whisper 实现音频自动转录为字幕
- 接入 Google Translate 自动翻译与 ElevenLabs TTS 配音
- 时间线波形可视化与内置镜头变化检测，支持帧精确剪辑点

## 适用场景

- 为影视内容制作和编辑多格式字幕
- 用语音自动转录快速生成字幕初稿
- 翻译字幕并利用翻译记忆与术语库保持一致性
- 将字幕导出为音频或生成硬字幕视频

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L12: Tero Subtitler is an open source, cross-platform, and free subtitle editing software for Windows, macOS and Linux.
> L54: ### whisper.cpp / Faster-Whisper
> L56: For the automatic transcription of audio to subtitles.

## 星数曲线

```mermaid
xychart-beta
    title "URUWorks/TeroSubtitler 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 470 --> 479
    line [471, 472, 471, 472, 473, 474, 475, 477, 478, 476, 476]
```

2026-11-19 471 → 2026-12-18 476（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `40d5a7e560cc` · [字段定义](../../DATASET.md)*
