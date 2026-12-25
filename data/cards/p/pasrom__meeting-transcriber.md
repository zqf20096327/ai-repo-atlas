# pasrom/meeting-transcriber

⭐ 299 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转录工具：自动录制并离线转写 Teams/Zoom/Webex**

运行于 Apple Silicon Mac 菜单栏的应用：检测到 Teams、Zoom 或 Webex 会议后自动录制应用音频与麦克风双轨，在设备本地用 WhisperKit 或 Parakeet 转写，并用 FluidAudio 做说话人分离，生成 Markdown 会议纪要。纪要摘要可选 Claude Code CLI、OpenAI 兼容端点（Ollama/LM Studio）或关闭。音频不上传、无账号；安装需 macOS 14.2+，通过 Homebrew Cask、DMG 或源码运行，ffmpeg 为可选格式扩展。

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
- 本地转写引擎可选 WhisperKit（99+ 语言）或 Parakeet TDT v3（25 种欧盟语言）
- 设备端说话人分离（FluidAudio/CoreML/ANE，支持最多 8 说话人模式）
- 纪要生成支持 Claude CLI、Ollama/LM Studio 等 OpenAI 兼容端点或仅存转录

## 适用场景

- 法务、医疗、签署 NDA 的团队需要会议内容不出本机的录制与转写
- 离线环境下为会议生成带说话人区分的 Markdown 纪要
- 用本地 LLM 或自己的 Claude CLI 按自定义模板生成会议总结
- 将已有转录文件批量重新生成会议纪要

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L64: - **On-device transcription** — Two engines, selectable in Settings:
> L74: - **AI meeting notes generation** — Structured Markdown via Claude Code CLI, OpenAI-compatible APIs (Ollama, LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25"]
    y-axis "stars" 260 --> 302
    line [263, 269, 270, 271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 299, 299]
```

2026-11-26 263 → 2026-12-25 299（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `960b30abf42d` · [字段定义](../../DATASET.md)*
