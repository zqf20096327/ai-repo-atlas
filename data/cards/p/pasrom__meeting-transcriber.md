# pasrom/meeting-transcriber

⭐ 299 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转写器：自动录制会议并在设备上转写分讲者**

面向 macOS 的菜单栏应用：自动检测 Teams/Zoom/Webex 会议并录制应用音频与麦克风双轨，设备端转写（WhisperKit / Parakeet TDT v3 / Cohere Transcribe，可选）、讲话人分离（FluidAudio/CoreML/ANE）与跨会议讲话人识别，生成 Markdown 会议纪要；摘要可接 Claude Code CLI、OpenAI 兼容 API（Ollama/LM Studio 等）或关闭。音频不上传，无需账号。要求 Apple Silicon 与 macOS 14.2+，通过 Homebrew Cask 或源码运行，MKV/WebM 需 ffmpeg。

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
- 设备端转写两引擎可选：WhisperKit（99+ 语言）与 Parakeet TDT v3（25 种欧洲语言）
- 基于 FluidAudio/CoreML/ANE 的设备端讲话人分离与声纹识别
- 纪要摘要支持 Claude CLI、OpenAI 兼容 API 或仅存转写

## 适用场景

- 在法务/医疗/NDA 场景下本地转写会议，音频不出本机
- 为已保存的转写文本批量生成 Markdown 会议纪要
- 离线环境下完成录制、转写与本地模型摘要

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L64: - **On-device transcription** — Two engines, selectable in Settings:
> L69: - **On-device speaker diarization** — FluidAudio via CoreML/ANE — no HuggingFace token needed; three modes: standar

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26"]
    y-axis "stars" 266 --> 302
    line [269, 270, 271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 299, 299]
```

2026-11-27 269 → 2026-12-26 299（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d5c614ea6ccb` · [字段定义](../../DATASET.md)*
