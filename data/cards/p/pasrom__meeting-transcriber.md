# pasrom/meeting-transcriber

⭐ 299 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转录工具：自动录制 Teams/Zoom/Webex 并转写分人**

面向 macOS（Apple Silicon，14.2+）的菜单栏应用：检测 Teams、Zoom、Webex 会议后自动双轨录制应用音频与麦克风，全部在本机完成语音转写与说话人分离，音频不上传。转录引擎可选 WhisperKit、Parakeet TDT v3 或 Cohere Transcribe 2.0，分人由 FluidAudio 经 CoreML/ANE 完成。会议纪要生成可接 Claude CLI、OpenAI 兼容 API（Ollama、LM Studio 等）或关闭。安装走 Homebrew Cask、DMG 或源码构建，支持多格式文件导入、Notion 导出与本地自动化 API。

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

- 自动检测 Teams/Zoom/Webex 会议并双轨录制（应用音频+麦克风）
- 端上转写双引擎：WhisperKit（99+ 语言）与 Parakeet TDT v3（25 种欧洲语言）
- 端上说话人分离（FluidAudio/CoreML/ANE，最多 8 人）无需 HuggingFace token
- 纪要生成可选 Claude CLI、Ollama/LM Studio 等 OpenAI 兼容端点或仅存转录

## 适用场景

- 团队会议结束后自动生成分人转录与 Markdown 纪要
- 受 NDA 约束或涉敏感行业时离线记录会议
- 把已有录音/转录文件转成会议纪要

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L64: - **On-device transcription** — Two engines, selectable in Settings:
> L74: - **AI meeting notes generation** — Structured Markdown via Claude Code CLI, OpenAI-compatible APIs (Ollama, LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 250 --> 303
    line [254, 263, 269, 270, 271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 299, 299]
```

2026-11-25 254 → 2026-12-24 299（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c8c05a0484af` · [字段定义](../../DATASET.md)*
