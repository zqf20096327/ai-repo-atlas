# juinwei7/Shiyin

⭐ 224 · C# · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/juinwei7/Shiyin) · [官网](https://shiyin.weibuilds.com) · 个人维护 · 中文 README

**给 Mac 用户的本地会议记录应用：无机器人录制 Zoom/Meet/Teams**

面向 macOS 的会议笔记应用：录制线下或线上会议（Zoom、Meet、Teams 无需机器人接入），实时显示转录，会后在本机重新转录并识别说话人，再由用户自备的 Claude、Codex 或 API 撰写带时间戳的笔记，点击时间戳可跳回录音。录音、转录与说话人识别全部本地运行，录音不上传；需 Apple Silicon 与 macOS 26。支持模板、术语表、MCP 只读接入与 Markdown/PDF/Word 导出。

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

- whisper.cpp + Breeze ASR 25 本地转录，可切换 llama.cpp + Qwen3-ASR 或 macOS 内置识别
- 声纹记忆说话人并自动填名，支持合并/重标注等修正操作
- 摘要器可接 Claude Code、Codex CLI、Anthropic/OpenAI/Gemini API 或 OpenAI 兼容 API（含本机 Ollama/LM Studio）
- 通过 MCP 让 Claude Code、Codex 等工具只读搜索会议记录

## 适用场景

- 开会时实时看转录并随时打书签，会后自动生成决议与行动项
- 不希望会议录音上传云端的本地化转录需求
- 把会议记录导出为 Markdown/PDF/Word 分享给同事
- 用 Claude Code 等工具跨会议查询行动项并写周报

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: A meeting-notes app for macOS. Record a meeting (in person or online) and watch a live transcript as it happens. Aft
> L38: - **Local transcription**: whisper.cpp + Breeze ASR 25 (MediaTek), with your glossary as the prompt. In Settings yo
> L51:  - Summarizers: Claude Code, Codex CLI, Anthropic API, OpenAI API, Gemini API, an OpenAI-compatible API (Groq, Open

## 星数曲线

```mermaid
xychart-beta
    title "juinwei7/Shiyin 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 141 --> 231
    line [148, 149, 150, 153, 155, 176, 183, 184, 186, 187, 190, 192, 196, 197, 208, 211, 214, 215, 216, 217, 223, 224]
```

2026-11-13 148 → 2026-12-12 224（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `493a57c129f8` · [字段定义](../../DATASET.md)*
