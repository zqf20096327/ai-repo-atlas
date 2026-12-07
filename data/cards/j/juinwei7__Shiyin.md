# juinwei7/Shiyin

⭐ 216 · C# · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/juinwei7/Shiyin) · [官网](https://shiyin.weibuilds.com) · 个人维护 · 中文 README

**给 Mac 用户：本地录音转写、识别发言人并生成带时间戳会议纪要**

macOS 会议笔记应用：录制线下或 Zoom/Meet/Teams 线上会议（无需 bot 接入），录音在本机完成转写（whisper.cpp + Breeze ASR 25，可切换 llama.cpp + Qwen3-ASR 或 macOS 内置识别）、声纹识别发言人，再调用用户自备的 Claude Code/Codex/API 生成含摘要、决议、行动项的纪要，每条可点击跳回录音。录音不上传，转写与说话人识别全程本地；需 Apple Silicon 与 macOS 26。提供 DMG 安装包，亦可从源码构建。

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

- 本地转写：whisper.cpp + Breeze ASR 25，可选 llama.cpp + Qwen3-ASR 1.7B
- 声纹记忆发言人，姓名跨会议自动填充且仅存本机
- 纪要每条带时间戳，可点击跳回录音对应位置
- MCP 只读接口让 Claude Code/Codex/Claude Desktop 检索会议内容

## 适用场景

- 线上会议不开 bot、不上传录音的本地纪要
- 中英日混合会议转写与发言人区分
- 用自有 Claude/OpenAI API key 生成摘要与行动项
- 跨会议全文搜索并向 AI 工具开放会议数据

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A meeting-notes app for macOS. Record a meeting (in person or online) and watch a live transcript as it happens. Aft
> L9: - Recording, transcription and speaker identification all run locally; recordings are never uploaded
> L38: - **Local transcription**: whisper.cpp + Breeze ASR 25 (MediaTek), with your glossary as the prompt. In Settings yo

## 星数曲线

```mermaid
xychart-beta
    title "juinwei7/Shiyin 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 100 --> 226
    line [110, 140, 141, 142, 148, 149, 150, 153, 155, 176, 183, 184, 186, 187, 190, 192, 196, 197, 208, 211, 214, 215, 216]
```

2026-11-07 110 → 2026-12-07 216（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `929a5d92f3d1` · [字段定义](../../DATASET.md)*
