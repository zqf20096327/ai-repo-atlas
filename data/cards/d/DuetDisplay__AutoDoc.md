# DuetDisplay/AutoDoc

⭐ 82 · TypeScript · AGPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/DuetDisplay/AutoDoc) · [官网](https://getautodoc.com/) · 组织维护

**本地运行的会议记录应用：转录、笔记、屏幕录制回放**

面向 macOS 与 Windows 的开源会议笔记应用：录制屏幕、麦克风与系统音频，在设备上完成转录、生成可编辑的摘要笔记，并支持点击时间戳回放对应视频片段。通过本地 Ollama 实例运行笔记与 Ask AI 模型，无需账号或 API key。内置会议自动检测、日历联动、全文搜索与 AES-256 加密存储。硬件要求为 Apple Silicon 或 x64 Windows、8 GB 内存起步；低配机器仅支持英文并使用更小的笔记模型，Ask AI 仅在可 GPU 加速的机器上出现。采用 AGPL v3 许可。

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

- 设备端转录与本地 Ollama 笔记生成，无需账号或 API key
- 点击笔记时间戳回放对应录屏时刻，支持多轨音频（Me/Them 标注）
- 支持 27 种会议语言，导出 PDF/Word/Markdown，全量 AES-256-GCM 加密
- 连接 Google/Microsoft 日历，按事件自动录制 Zoom/Meet/Teams/Webex/Slack 会议

## 适用场景

- 本地保存会议录音并生成可编辑笔记与摘要
- 回看会议中某个结论对应的录屏片段
- 在无云 API 的环境下跨会议提问并检索记录

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: AutoDoc is an open-source, local-first meeting notes app for macOS and Windows. Record your screen and meeting audio
> L22: - **Local notes, no accounts.** Notes run through a local Ollama instance AutoDoc manages. No AutoDoc account, no A
> L137: AutoDoc is a single Electron app. The **main process** owns recording, the transcription and summarization pipelin

## 星数曲线

```mermaid
xychart-beta
    title "DuetDisplay/AutoDoc 星数(近 19 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 23 --> 87
    line [29, 30, 31, 28, 39, 68, 69, 70, 71, 72, 73, 74, 76, 77, 78, 80, 81, 82, 82]
```

2026-10-28 29 → 2026-11-30 82（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bea3bc44f932` · [字段定义](../../DATASET.md)*
