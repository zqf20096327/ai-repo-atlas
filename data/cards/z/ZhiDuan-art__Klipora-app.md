# ZhiDuan-art/Klipora-app

⭐ 13 · 推送 2026-12-30 · [GitHub](https://github.com/ZhiDuan-art/Klipora-app) · 个人维护 · 中文 README

**Apple Silicon Mac 本地 AI 创作工作站：生成、配音与多轨剪辑一体**

面向 Apple Silicon Mac 的原生 SwiftUI 应用，将 AI Agent、图像/视频生成、本地神经语音与多轨视频剪辑整合到单一工作流：通过本地 Antigravity/Claude Code/Codex CLI agent 驱动项目创建并可非破坏性写入时间线，内置 60 风格视觉库、BreezyVoice/Kokoro/Qwen3-TTS 本地语音与 Breeze-ASR 离线字幕，支持 58 种 FFmpeg 转场与 -14 LUFS 广播级音频母带导出，另提供 Google Colab 云端 GPU 桥与可选 OpenAI/Gemini 图像 API。模型权重不随仓库分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 agent（Antigravity/Claude Code/Codex CLI）直接操控多轨时间线
- 本地神经语音：BreezyVoice、Kokoro 82M、Qwen3-TTS 与离线 Breeze-ASR 字幕
- 多轨剪辑器支持全部 58 种 FFmpeg xfade 转场与 10-bit HEVC/H.264 导出
- Google Colab OAuth 桥接 L4/G4/A100 云端生成与 GPU Keep-Warm

## 适用场景

- 在单台 Mac 上完成提示词到成片的图像/视频生成与剪辑
- 用本地 TTS 为视频配音并自动生成字幕
- 通过 AI agent 自动编排时间线剪辑

## 场景标签

`图像生成` `语音合成` `视频生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: **All-in-One Local AI Agent Studio, Image/Video Generator, Neural Voice & Multitrack Video Editor for Apple Silicon*
> L61: - **"Create" AI Agent Home & Local Skills Hub**:
> L68: - **Local Neural Voice Studio (`BreezyVoice` + `Kokoro 82M` + `Qwen3-TTS VoiceDesign`)**:

## 星数曲线

```mermaid
xychart-beta
    title "ZhiDuan-art/Klipora-app 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-07 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6f7b7e2ca8d5` · [字段定义](../../DATASET.md)*
