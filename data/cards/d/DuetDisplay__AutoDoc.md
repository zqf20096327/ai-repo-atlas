# DuetDisplay/AutoDoc

⭐ 86 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/DuetDisplay/AutoDoc) · [官网](https://getautodoc.com/) · 组织维护 · 中文 README

**macOS/Windows 本地运行的会议笔记应用：转录、笔记与回放不出本机**

开源、本地优先的会议笔记桌面应用（Electron + React）：录屏与会议音频多轨采集，本机完成转录、生成可编辑的摘要与话题笔记，点击笔记时间戳可跳转回放视频瞬间；支持 Ask AI 跨会议问答、全文搜索、PDF/Word/Markdown 导出，以及 Google/Microsoft/本地日历的自动会议检测与录制。转录与笔记依赖 MLX Whisper、Parakeet、Ollama 管理的本地模型，无需账号与 API key；录制内容 AES-256-GCM 加密存储。限制：不支持 Intel Mac 与 Windows ARM，Ask AI 仅在 GPU 加速机型上提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕、麦克风、系统音频多轨录制，笔记时间戳点击回放
- 本机转录（MLX Whisper/Parakeet/Canary），支持 27 种会议语言
- 本地 Ollama 实例生成笔记与跨会议 Ask AI（qwen3/llama3.2 模型）
- 日历自动检测 Zoom/Meet/Teams/Webex/Slack 会议并可按事件自动录制

## 适用场景

- 线上会议后获得可编辑的摘要笔记并回放关键片段
- 在无法使用云服务或需要数据不出本机的环境下做会议记录
- 跨多场会议向 AI 提问并检索历史讨论内容

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: AutoDoc is an open-source, local-first meeting notes app for macOS and Windows. Record your screen and meeting audio
> L22: - **Local notes, no accounts.** Notes run through a local Ollama instance AutoDoc manages. No AutoDoc account, no A
> L137: AutoDoc is a single Electron app. The **main process** owns recording, the transcription and summarization pipelin

## 星数曲线

```mermaid
xychart-beta
    title "DuetDisplay/AutoDoc 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 73 --> 87
    line [74, 76, 77, 78, 80, 81, 82, 83, 84, 85, 86]
```

2026-11-19 74 → 2026-12-18 86（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2b34b04030f7` · [字段定义](../../DATASET.md)*
