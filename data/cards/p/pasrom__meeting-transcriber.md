# pasrom/meeting-transcriber

⭐ 301 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转录工具：录制 Teams/Zoom/Webex 并本地转写分人**

面向 macOS 的菜单栏应用，自动检测并录制 Teams、Zoom、Webex 会议，在本机完成语音转写与说话人分离，生成 Markdown 会议纪要；音频不上传、无账号。转写支持 WhisperKit 与 Parakeet 双引擎及自定义词表，纪要摘要可选 Claude CLI、OpenAI 兼容 API（Ollama/LM Studio 等）或关闭。需 Apple Silicon 与 macOS 14.2+，经 Homebrew Cask、DMG 或源码运行；ffmpeg 为可选依赖，仅 MKV/WebM 格式需要。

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
- 本机转写：WhisperKit（99+语言）与 Parakeet TDT v3（25 种欧洲语言）可选
- 基于 FluidAudio/CoreML 的本机说话人分离，最多支持 8 人（Nemotron 3）
- 纪要生成可选 Claude CLI、Ollama/LM Studio 等 OpenAI 兼容端点或仅保存转写文本

## 适用场景

- 法律/医疗/NDA 等场景下本地留存会议记录
- 离线环境下转写会议并生成纪要
- 用本地 LLM 自动产出结构化 Markdown 会议纪要
- 会议音频与文本不出本机的隐私需求

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L64: - **On-device transcription** — Two engines, selectable in Settings:
> L93: - macOS 14.2+ on Apple Silicon (required for CATapDescription audio capture and the Neural Engine)

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-27"]
    y-axis "stars" 268 --> 301
    line [270, 271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 299, 299]
```

2026-11-28 270 → 2026-12-27 299（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d6fab944ce68` · [字段定义](../../DATASET.md)*
