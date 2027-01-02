# juinwei7/Shiyin

⭐ 265 · C# · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/juinwei7/Shiyin) · [官网](https://shiyin.weibuilds.com) · 个人维护 · 中文 README

**macOS 会议笔记应用：本地转写录音、识别说话人并用自有 AI 生成笔记**

面向 macOS（Apple Silicon）用户的会议笔记应用：录制线下或 Zoom/Meet/Teams 线上会议并显示实时转写，停止后在本地用 whisper.cpp 或 Breeze ASR 25 重新转写并识别说话人；会议纪要由用户自备的 Claude Code、Codex CLI、Anthropic/OpenAI/Gemini API 或 OpenAI 兼容 API（含本地 Ollama/LM Studio）生成，每条内容带时间戳可点击回放。支持多语言会议、术语表纠错、声纹记忆说话人、MCP 让 AI 工具读取会议、导出 Markdown/PDF/Word 等。录制与转写不上传，纪要生成需联网。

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

- 本地转写：whisper.cpp + Breeze ASR 25，可切换 llama.cpp + Qwen3-ASR
- 说话人识别与声纹记忆，声纹仅存本机
- 纪要由用户自备的 Claude/ChatGPT/Gemini API 或本地 Ollama/LM Studio 生成，每条带时间戳
- MCP 集成：Claude Code/Codex/Claude Desktop 可列出并检索会议

## 适用场景

- 录制线上会议并自动生成带时间戳的会议纪要
- 英文/中文/日文/粤语/韩文会议的本地转写
- 让 AI 工具跨会议检索纪要并生成周报
- 离线环境下录制并转写会议（无需上传）

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A meeting-notes app for macOS. Record a meeting (in person or online) and watch a live transcript as it happens. Aft
> L38: - **Local transcription**: whisper.cpp + Breeze ASR 25 (MediaTek), with your glossary as the prompt. In Settings yo
> L51:  - Summarizers: Claude Code, Codex CLI, Anthropic API, OpenAI API, Gemini API, an OpenAI-compatible API (Groq, Open

## 星数曲线

```mermaid
xychart-beta
    title "juinwei7/Shiyin 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 206 --> 270
    line [211, 214, 215, 216, 217, 223, 224, 226, 229, 236, 240, 244, 245, 250, 251, 263, 265, 265]
```

2026-12-03 211 → 2027-01-02 265（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e4c3fd91b282` · [字段定义](../../DATASET.md)*
