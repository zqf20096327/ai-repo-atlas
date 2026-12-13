# juinwei7/Shiyin

⭐ 226 · C# · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/juinwei7/Shiyin) · [官网](https://shiyin.weibuilds.com) · 个人维护 · 中文 README

**macOS 会议笔记应用：本地转录录音并生成带时间戳的纪要**

面向 macOS 用户的会议笔记应用：录制线上（Zoom/Meet/Teams）或线下会议并显示实时字幕，会后在本机完成转写与说话人识别，再调用用户自备的 Claude Code、Codex CLI 或各类 API 生成含时间戳的摘要、决定与行动项，点击时间戳可跳回录音原句。录音、转写、声纹识别全部本地运行，不上传录音；支持术语表纠正误听词、待确认项问答流程、Markdown/PDF/Word 导出与 MCP 只读接入 AI 工具。要求 Apple Silicon 与 macOS 26，模型约 1.7 GB 首次使用时下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录音、转写与说话人识别全部本地运行，录音不上传
- whisper.cpp + Breeze ASR 25 本地转写，可切换 llama.cpp + Qwen3-ASR 或 macOS 内置识别
- 纪要每条带时间戳，点击跳回录音对应位置
- 支持 MCP 让 Claude Code/Codex 等工具读取会议数据，默认只读

## 适用场景

- 开会时实时看字幕并随手标记重点
- 会后自动生成摘要、决定与行动项并导出分享
- 通过 Ask 标签页用自然语言查询历史会议内容

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A meeting-notes app for macOS. Record a meeting (in person or online) and watch a live transcript as it happens. Aft
> L9: - Recording, transcription and speaker identification all run locally; recordings are never uploaded
> L38: - **Local transcription**: whisper.cpp + Breeze ASR 25 (MediaTek), with your glossary as the prompt. In Settings yo

## 星数曲线

```mermaid
xychart-beta
    title "juinwei7/Shiyin 星数(近 22 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 142 --> 233
    line [149, 150, 153, 155, 176, 183, 184, 186, 187, 190, 192, 196, 197, 208, 211, 214, 215, 216, 217, 223, 224, 226]
```

2026-11-14 149 → 2026-12-13 226（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `fa7a9816fc93` · [字段定义](../../DATASET.md)*
