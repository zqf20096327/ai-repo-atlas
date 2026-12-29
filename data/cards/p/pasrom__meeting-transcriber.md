# pasrom/meeting-transcriber

⭐ 301 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转录工具：自动录制 Teams/Zoom/Webex 并离线转写分人**

macOS 菜单栏应用：检测并自动录制 Teams/Zoom/Webex 通话，在本机完成语音转写（WhisperKit/Parakeet 等）与说话人分离（FluidAudio），生成 Markdown 会议纪要。音频不上传，无需账号与入会机器人。摘要环节可选 Claude CLI、OpenAI 兼容本地模型（Ollama/LM Studio/llama.cpp）或关闭。要求 Apple Silicon 与 macOS 14.2+；浏览器/麦克风检测及 ffmpeg（MKV/WebM）为可选功能。MIT 许可，经 Homebrew Cask 或源码安装。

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

- 自动检测 Teams/Zoom/Webex 会议并录制，可选浏览器与麦克风输入检测
- 本机转写双引擎（WhisperKit 99+ 语言 / Parakeet TDT v3 25 语言）与说话人分离（含重叠感知模式）
- 会议纪要生成支持 Claude CLI、OpenAI 兼容 API（Ollama、LM Studio 等）或仅存转录
- Homebrew 版提供本地 HTTP 自动化 API、Hooks、Stream Deck/快捷键控制与 Notion 导出

## 适用场景

- 法律、医疗、NDA 等场景下离线记录会议内容，音频不出本机
- 会议后自动生成分说话人的 Markdown 纪要并可导出 Notion
- 用本地大模型（如 Ollama 的 llama3.1）生成会议摘要
- 对已有音频文件导入并转写为带说话人标注的文稿

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L64: - **On-device transcription** — Two engines, selectable in Settings:
> L74: - **AI meeting notes generation** — Structured Markdown via Claude Code CLI, OpenAI-compatible APIs (Ollama, LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 17 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-28", "2026-12-29"]
    y-axis "stars" 268 --> 304
    line [271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 299, 301, 301]
```

2026-11-30 271 → 2026-12-29 301（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `aae4d8fe4dd2` · [字段定义](../../DATASET.md)*
