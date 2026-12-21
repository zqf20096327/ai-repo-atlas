# stenolabs/stenoai

⭐ 1,405 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/stenolabs/stenoai) · [官网](https://stenoai.co/) · 组织维护

**面向涉密对话的本地 AI 会议记事本与转录笔记工具**

隐私优先的 AI 记事本应用，覆盖 macOS、Windows（alpha）与 Linux，默认用本地模型录制、转录、总结并问答会议内容，外部云服务为可选。核心机制包括 Parakeet/Whisper 本地转录、说话人分离、日历自动检测会议、Markdown 笔记存储，以及通过 MCP server 让 Claude、Cursor 等应用只读访问会议笔记；支持 Linear/Notion/Jira 等动作集成（需逐次批准）。提供安装包，另有 skills/steno 与 granola-to-steno 两个 Python 编写的 agent 技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 默认本地 AI 处理录音、转录与总结，外部服务商可选
- Parakeet TDT v3 支持 25 种欧洲语言实时转录（Apple Silicon/MLX），Whisper 支持 99 种语言事后转录
- 内置只读 MCP server，供 Claude、Cursor、Claude Code、Codex 读取会议记录
- 支持 OpenRouter、OpenAI、Anthropic、AWS Bedrock 或任意 OpenAI 兼容端点作为可选云模型

## 适用场景

- 在涉密或合规敏感环境中本地记录并总结会议
- 录制线上会议并自动生成带说话人标签的转录笔记
- 让本地 AI agent 读取历史会议笔记做跨会议问答与行动项提取
- 从 Granola 迁移既有会议笔记历史

## 场景标签

`知识库管理` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15:  StenographAI is a privacy-first AI notepad for confidential conversations. Record, summarise, and query meetings w
> L42: - **Privacy-first**: local AI processes your recordings, transcripts, and summaries on your device. External AI pro
> L60: - **Multi-language (25 live, 99 total)** — Parakeet covers 25 European languages with live transcription; Whisper h

## 星数曲线

```mermaid
xychart-beta
    title "stenolabs/stenoai 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21"]
    y-axis "stars" 1392 --> 1407
    line [1393, 1394, 1395, 1398, 1399, 1400, 1399, 1400, 1404, 1405, 1406, 1405, 1405]
```

2026-11-22 1,393 → 2026-12-21 1,405（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5ec39b790060` · [字段定义](../../DATASET.md)*
