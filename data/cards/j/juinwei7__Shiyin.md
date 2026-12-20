# juinwei7/Shiyin

⭐ 244 · C# · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/juinwei7/Shiyin) · [官网](https://shiyin.weibuilds.com) · 个人维护 · 中文 README

**Mac 本地会议笔记应用：本地转录+说话人识别+AI 摘要**

面向 macOS 用户的会议笔记应用：录制线下或 Zoom/Meet/Teams 线上会议（不使用 bot），实时显示转写；录制与转写在本地完成，录音不上传。内置 whisper.cpp 与 Breeze ASR 25 本地转录，可切换 llama.cpp + Qwen3-ASR 或 macOS 内置识别；支持说话人识别与声纹记忆。笔记摘要通过用户已有的 Claude Code、Codex CLI 或各家 API 生成，每条笔记带时间戳可跳转回放。仅支持 Apple Silicon 与 macOS 26，提供 DMG 安装包，不经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地转录 whisper.cpp + Breeze ASR 25，可选 llama.cpp + Qwen3-ASR，录音不上传
- 说话人识别、声纹记忆与术语表辅助的转写纠错
- 笔记经 Claude Code/Codex CLI/各家 API 生成，条目带可点击时间戳
- 导出 Markdown/PDF/Word/字幕，支持 MCP 让 AI 工具读取会议

## 适用场景

- 线上会议中本地录制并生成带时间戳的会议纪要
- 中文/英/日多语言会议的离线转录与说话人区分
- 用已有的 Claude Code 或 API key 按模板总结会议

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: A meeting-notes app for macOS. Record a meeting (in person or online) and watch a live transcript as it happens. Aft
> L38: - **Local transcription**: whisper.cpp + Breeze ASR 25 (MediaTek), with your glossary as the prompt. In Settings yo
> L86: |Summarizer|One of: a signed-in Claude Code (`claude`), Codex CLI (`codex`; the Codex desktop app alone works too),

## 星数曲线

```mermaid
xychart-beta
    title "juinwei7/Shiyin 星数(近 21 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 178 --> 250
    line [184, 186, 187, 190, 192, 196, 197, 208, 211, 214, 215, 216, 217, 223, 224, 226, 229, 236, 240, 244, 244]
```

2026-11-21 184 → 2026-12-20 244（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `499d0e46e404` · [字段定义](../../DATASET.md)*
