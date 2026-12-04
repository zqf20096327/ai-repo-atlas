# ThinkInAIXYZ/deepchat

⭐ 6,426 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**本地优先的跨平台 AI Agent 桌面客户端，统一接入云/本地模型**

基于 Electron 的开源、本地优先 AI Agent 桌面客户端，将模型、工具、Skills、ACP agent、Tape 会话记录与长时会话整合在一个桌面应用中。支持 MCP（Resources/Prompts/Tools、多传输、inMemory 服务）、Skill 安装/导入导出、消息应用远程控制（Telegram、飞书、QQBot、Discord、微信 iLink），并提供云 LLM 与本地 Ollama 模型的统一管理。提供 Windows/macOS/Linux 安装包与 Homebrew 安装方式，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tape.systems 会话记录：可恢复、可追溯、可检查的 agent 工作历史
- MCP 完整支持（多传输、inMemory 服务、DeepLink 一键安装）
- ACP agent 集成，外部 agent 以一等条目出现在模型选择器
- 远程控制：从 Telegram/飞书/QQBot/Discord/微信 iLink 操作桌面会话

## 适用场景

- 在一个桌面应用中统一使用多家云 LLM 与本地 Ollama 模型
- 通过 MCP 与 Skills 定制带工具调用的 agent 会话
- 在手机消息应用中远程操控桌面上的 AI 会话
- 与 Claude Code/Cursor 等工具互导 Skills

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  DeepChat - Open-Source Local-First AI Agent Desktop Client
> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,
> L105: - 🌐 **Multiple Cloud LLM Provider Support**: DeepSeek, OpenAI, Moonshot/Kimi, Grok, Gemini, Anthropic, and more

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 6366 --> 6431
    line [6384, 6371, 6385, 6388, 6390, 6391, 6397, 6398, 6403, 6407, 6406, 6407, 6409, 6410, 6407, 6409, 6412, 6414, 6413, 6417, 6422, 6426]
```

2026-11-01 6,384 → 2026-12-04 6,426（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `eae2e156b2de` · [字段定义](../../DATASET.md)*
