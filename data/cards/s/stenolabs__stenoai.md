# stenolabs/stenoai

⭐ 1,409 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/stenolabs/stenoai) · [官网](https://stenoai.co/) · 组织维护

**面向机密对话的隐私优先本地 AI 会议记事本**

StenographAI 是一款跨平台（macOS/Windows/Linux）会议记录应用：录制系统音频与麦克风后，在设备上用本地模型（Parakeet、Whisper、Sortformer/Nemotron）生成实时转写、说话人分离与摘要，笔记以 Markdown 保存。支持对话式查询会议内容、附加文档问答、图表生成，并可经 MCP 服务器向 Claude Desktop、Cursor 等 agent 提供只读会议访问；外部云模型（OpenRouter、OpenAI、Anthropic、Bedrock 等）为可选项，默认走本地 AI。面向政府/国防等对机密性有要求的场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 AI 默认处理录音、转写与摘要，外部提供商可选
- Parakeet 支持 25 种语言实时转写，Whisper 覆盖 99 种语言事后转写
- 通过内置 MCP 服务器让 Claude Desktop/Cursor/Claude Code/Codex 只读访问会议笔记
- 连接 Linear/Notion/Jira/Confluence，经批准后执行后续操作

## 适用场景

- 录制并总结涉密会议，数据不出设备
- 会中实时查看自己与他人的发言标签
- 让编码 agent 读取会议笔记以提取行动项或起草文档
- 从 Granola 迁移历史会议笔记

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15:  StenographAI is a privacy-first AI notepad for confidential conversations. Record, summarise, and query meetings w
> L42: - **Privacy-first**: local AI processes your recordings, transcripts, and summaries on your device. External AI pro
> L61: - **Multi-language (25 live, 99 total)** — Parakeet covers 25 European languages with live transcription; Whisper h

## 星数曲线

```mermaid
xychart-beta
    title "stenolabs/stenoai 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1398 --> 1410
    line [1400, 1399, 1400, 1404, 1405, 1406, 1405, 1406, 1409, 1409]
```

2026-12-02 1,400 → 2026-12-31 1,409（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9f59bef75d3c` · [字段定义](../../DATASET.md)*
