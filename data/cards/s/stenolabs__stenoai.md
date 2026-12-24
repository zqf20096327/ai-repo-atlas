# stenolabs/stenoai

⭐ 1,406 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/stenolabs/stenoai) · [官网](https://stenoai.co/) · 组织维护

**本地 AI 会议记事本：录音、转写、总结与问答**

跨 Windows/Linux/macOS 的桌面 AI 记事应用，面向涉密对话场景：默认在本机用本地模型完成录音、转写、说话人分离、摘要与笔记问答，外部云端服务商为可选项。支持会议自动检测与录制、全局快捷键、多语言转写（Parakeet 25 种实时、Whisper 99 种）、Markdown 导出与 Obsidian 同步，并内置 MCP 服务器让 Claude、Cursor 等 AI 应用只读访问会议笔记。Windows 版标注为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 默认本地 AI 处理录音、转写与摘要，外部服务商可选
- Parakeet TDT v3 在 Apple Silicon 上实时转写，Whisper 支持 99 种语言
- 内置只读 MCP 服务器与 /steno 技能，供 Claude/Cursor 等 agent 读取会议笔记
- 连接 Linear、Notion、Jira 等，经用户批准后执行后续动作

## 适用场景

- 政府/国防等场景下的涉密会议录音与纪要生成
- 线上线下会议的自动检测、录制与即时转写
- 跨多份会议笔记提问、提取行动项或起草文档
- 通过 agent 技能把本地会议笔记接入 AI 编码工具

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15:  StenographAI is a privacy-first AI notepad for confidential conversations. Record, summarise, and query meetings w
> L42: - **Privacy-first**: local AI processes your recordings, transcripts, and summaries on your device. External AI pro
> L57: - **Connect** — Give the Claude desktop app, Cursor, Claude Code and Codex read-only access to your meetings throug

## 星数曲线

```mermaid
xychart-beta
    title "stenolabs/stenoai 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-24"]
    y-axis "stars" 1394 --> 1407
    line [1395, 1398, 1399, 1400, 1399, 1400, 1404, 1405, 1406, 1405, 1406]
```

2026-11-25 1,395 → 2026-12-24 1,406（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `06db6db720d7` · [字段定义](../../DATASET.md)*
