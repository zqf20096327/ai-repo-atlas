# pasrom/meeting-transcriber

⭐ 298 · Swift · MIT · 推送 2026-12-19 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转录应用：自动录制 Teams/Zoom/Webex 并在设备端转写**

面向 macOS 的菜单栏应用，自动检测 Teams/Zoom/Webex 会议并双轨录制应用音频与麦克风，在设备端用 WhisperKit 或 Parakeet 转写，用 FluidAudio 做说话人分离，再通过 Claude Code CLI 或 OpenAI 兼容端点（Ollama、LM Studio 等）生成 Markdown 会议纪要；全程不上传音频。支持自定义词表、跨会议说话人识别、多格式导入、Notion 导出与本地自动化 API。要求 macOS 14.2+，纪要生成需另行配置 Claude CLI 或本地 LLM 端点。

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

- 自动检测会议并双轨录制，设备端转写与说话人分离，音频不出本机
- WhisperKit（99+ 语言）与 Parakeet TDT v3（25 种欧洲语言）双引擎可选
- 纪要生成支持 Claude Code CLI 或任意 OpenAI 兼容端点
- 本地自动化 API 可通过 HTTP 无头驱动转写流水线

## 适用场景

- 法务、医疗、NDA 会议需要录音转写但音频不能上传云端
- 离线环境下记录会议并生成结构化纪要
- 把已有录音文件批量转写为带说话人标注的文本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L53: - **On-device transcription** — Two engines, selectable in Settings:
> L63: - **AI meeting notes generation** — Structured Markdown via Claude Code CLI, OpenAI-compatible APIs (Ollama, LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 21 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 247 --> 302
    line [251, 252, 254, 263, 269, 270, 271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 298]
```

2026-11-21 251 → 2026-12-20 298（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `800c9fae2342` · [字段定义](../../DATASET.md)*
