# pasrom/meeting-transcriber

⭐ 305 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 菜单栏应用：本地录制并转写 Teams/Zoom/Webex 会议**

面向需要会议留档又不希望音频外传的用户，自动检测 Teams、Zoom、Webex 通话并录制，在 Mac 上完成转写与说话人区分，输出 Markdown 会议纪要。转写由 WhisperKit、Parakeet 或 Cohere Transcribe 三个本地引擎完成；纪要可由本地模型、自备的 Claude CLI 或 OpenAI 兼容 API 生成，也可仅保存转写文本。录音需 Apple Silicon 与 macOS 14.2+，首次运行需下载约 1.6 GB 模型；MIT 许可，无账号无遥测。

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

- 双声道分别录制通话与麦克风音频，本地完成说话人区分（FluidAudio）
- 三种本地转写引擎：WhisperKit（99 语言）、Parakeet、Cohere Transcribe 2.0
- 纪要生成支持本地模型、Claude CLI 或任意 OpenAI 兼容 API，默认不发送任何文本
- 支持文件导入、实时字幕、自定义词表、Notion 导出与本地自动化 API

## 适用场景

- 法律、医疗或 NDA 会议需要全程不出本的录音转写
- 离线环境下录制会议并生成纪要（配本地模型）
- 自动记录线上会议并区分发言人后归档 Markdown 笔记

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: > **A native macOS menu bar app that records your Teams, Zoom and Webex calls and transcribes them on your Mac.** It
> L21: Meeting Transcriber records, transcribes and tells the speakers apart on your Mac. Your audio is never uploaded, an
> L85: - **Transcribes on your Mac** with one of three engines:

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-28", "2026-12-31"]
    y-axis "stars" 268 --> 308
    line [271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 299, 301, 305]
```

2026-12-01 271 → 2026-12-31 305（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0389391e953b` · [字段定义](../../DATASET.md)*
