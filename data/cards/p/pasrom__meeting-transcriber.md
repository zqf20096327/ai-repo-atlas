# pasrom/meeting-transcriber

⭐ 289 · Swift · MIT · 推送 2026-12-09 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转写器：自动录制 Teams/Zoom/Webex 并离线生成纪要**

运行在 macOS 菜单栏的会议转写应用：检测到 Teams/Zoom/Webex 通话后自动录制应用音频与麦克风双轨，在设备端用 WhisperKit 或 Parakeet TDT v3 转写，用 FluidAudio（CoreML/ANE）做说话人分离，再通过 Claude Code CLI 或 OpenAI 兼容 API（Ollama、LM Studio、llama.cpp）生成 Markdown 会议纪要，全程不上传云端。支持自定义词汇、会议纪要模板、Notion 导出、record-only 模式与本地 HTTP 自动化 API。需要 macOS 14.2+，提供 Homebrew Cask 与源码构建两种安装方式。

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

- 双轨录制加双轨说话人分离，避免回声串扰
- 设备端转写双引擎可选：WhisperKit（99+ 语言）与 Parakeet TDT v3（25 种欧盟语言）
- 纪要生成可自选后端：Claude Code CLI、Ollama、LM Studio 等 OpenAI 兼容端点
- 本地自动化 API 支持无头调用：POST 音频文件返回带说话人标签的转写

## 适用场景

- 团队会议自动转写并生成 Markdown 纪要，音频不出本机
- 法律、医疗等保密场景下替代云端录音转写服务
- 对已有转写文本批量生成会议纪要
- 通过自动化 API 把转写接入本地处理流水线

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L53: - **On-device transcription** — Two engines, selectable in Settings:
> L62: - **AI meeting notes generation** — Structured Markdown via Claude Code CLI, OpenAI-compatible APIs (Ollama, LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 236 --> 293
    line [240, 241, 243, 246, 249, 250, 251, 252, 254, 263, 269, 270, 271, 272, 274, 277, 278, 279, 280, 282, 289, 289]
```

2026-11-12 240 → 2026-12-11 289（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e5cc61aff680` · [字段定义](../../DATASET.md)*
