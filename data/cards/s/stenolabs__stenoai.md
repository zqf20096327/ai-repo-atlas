# stenolabs/stenoai

⭐ 1,406 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/stenolabs/stenoai) · [官网](https://stenoai.co/) · 组织维护

**面向政府/国防等机密对话的本地 AI 会议笔记应用**

隐私优先的桌面端 AI 会议记事本：录制会议后在本地完成转录、说话人区分与摘要，默认不经外部服务；可选接入 OpenRouter、OpenAI、Anthropic、AWS Bedrock 或任意 OpenAI 兼容端点作为云端模型。支持 Parakeet 实时转录（25 种语言）与 Whisper 停止后转录（99 种语言）、会议自动检测录制、聊天问答、通过 MCP 服务器让 Claude/Cursor 等读取笔记，以及 Linear/Notion/Jira 等待批准的后续动作。提供 macOS、Windows（alpha）、Linux 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 AI 转录与摘要，外部云模型为可选项
- Parakeet TDT v3 实时转录 25 种语言，Whisper 支持停止后转录 99 种语言
- 内置 MCP 服务器供 Claude/Cursor/Codex 只读访问会议笔记
- 通过 stenoai:// URL scheme 支持 Apple Shortcuts 与日历自动录制

## 适用场景

- 政府/国防场景下本地处理机密会议记录
- 跨会议提问、提取行动项、周回顾
- 从会议笔记起草规格或 PRD 文档
- 将 Granola 会议笔记迁移同步到本地存储

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L15:  StenographAI is a privacy-first AI notepad for confidential conversations. Record, summarise, and query meetings w
> L42: - **Privacy-first**: local AI processes your recordings, transcripts, and summaries on your device. External AI pro
> L43: - **Live speaker labels** — Real-time on-screen text as you speak via Parakeet TDT v3 on Apple Silicon (MLX). Grano

## 星数曲线

```mermaid
xychart-beta
    title "stenolabs/stenoai 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1397 --> 1407
    line [1398, 1399, 1400, 1399, 1400, 1404, 1405, 1406, 1405, 1406, 1406]
```

2026-11-27 1,398 → 2026-12-26 1,406（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9a0bec34b0cc` · [字段定义](../../DATASET.md)*
