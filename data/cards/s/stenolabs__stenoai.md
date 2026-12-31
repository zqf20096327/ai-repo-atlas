# stenolabs/stenoai

⭐ 1,409 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/stenolabs/stenoai) · [官网](https://stenoai.co/) · 组织维护

**为机密会议提供的本地优先 AI 会议记录本，支持录、转写、摘要与问答**

面向政府与国防等机密对话场景的桌面应用（macOS/Windows/Linux），默认用设备端本地模型完成录音、实时转写（Parakeet/Whisper）、说话人分离、会议摘要与问答；可选用云模型。提供 MCP server 让 Claude/Cursor 等读取会议记录，支持 Linear/Notion/Jira 的审批式后续动作，笔记以可编辑 Markdown 保存并可同步至 Obsidian。提供安装包与技能（skill）集成。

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

- 默认本地 AI 处理录音、转写与摘要，云端 provider 可选
- Parakeet TDT v3 实时说话人标签（Apple Silicon MLX），Stop 即出转写与首版摘要
- 内置只读 MCP server，供 Claude/Cursor/Claude Code/Codex 读取会议记录
- 25 种语言实时转写，Whisper 后处理支持 99 种语言

## 适用场景

- 在政府或国防场合记录并总结机密会议
- 会议结束立即获得可编辑的 Markdown 摘要与转写
- 让本地 agent 读取我的会议记录来整理行动项或起草文档

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15:  StenographAI is a privacy-first AI notepad for confidential conversations. Record, summarise, and query meetings w
> L42: - **Privacy-first**: local AI processes your recordings, transcripts, and summaries on your device. External AI pro
> L65: - **Bring your own cloud model** — Optional OpenRouter, OpenAI, Anthropic, your organisation's LiteLLM gateway, AWS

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `957b95c42fb0` · [字段定义](../../DATASET.md)*
