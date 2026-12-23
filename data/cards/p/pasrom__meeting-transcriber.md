# pasrom/meeting-transcriber

⭐ 299 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转写器：自动录制 Teams/Zoom/Webex 并本地转写分话者**

菜单栏应用，检测到 Teams/Zoom/Webex 通话时自动录制应用音频与麦克风双轨，本地完成转写（WhisperKit/Parakeet TDT v3 可选）、FluidAudio 说话人分离、双轨分轨 diarization，并经 Claude Code CLI 或 OpenAI 兼容 API 端点生成 Markdown 会议纪要；音频不上传云端。需 macOS 14.2+，且配置 Claude Code CLI 或 OpenAI 兼容端点之一；MKV/WebM 格式需 ffmpeg。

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

- 自动检测 Teams/Zoom/Webex 会议并双轨录制，无需窗口标题
- 本地转写双引擎：WhisperKit（99+ 语言）与 Parakeet TDT v3（25 种欧盟语言）
- FluidAudio 本地说话人分离，双轨分轨处理避免回声串扰
- 纪要生成支持 Claude Code CLI 或 Ollama/LM Studio 等 OpenAI 兼容端点

## 适用场景

- 会议录音、转写与纪要全流程留在本机完成，不经过第三方服务器
- 受保密要求约束的团队记录会议内容
- 离线环境下转写和整理已有音视频文件
- 通过本地自动化 API 无头驱动转写流水线做批处理

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L18: Meeting Transcriber runs the entire pipeline (recording, transcription, speaker diarization, summarization) on your
> L53: - **On-device transcription** — Two engines, selectable in Settings:

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 248 --> 303
    line [252, 254, 263, 269, 270, 271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 299, 299]
```

2026-11-24 252 → 2026-12-23 299（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `186393116fb7` · [字段定义](../../DATASET.md)*
