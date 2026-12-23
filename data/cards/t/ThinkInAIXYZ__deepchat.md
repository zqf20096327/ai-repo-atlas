# ThinkInAIXYZ/deepchat

⭐ 6,458 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**连接云/本地大模型的本地优先 AI Agent 桌面客户端**

基于 Electron 的开源桌面客户端，将模型、工具、Skills、agent 运行时与会话 Tape 集成于一个应用。支持 MCP（Resources/Prompts/Tools、多传输、一键安装）、ACP 外部 agent 集成、可通过 Telegram/飞书/QQBot/Discord/微信 iLink 远程控制会话。按 Tape.systems 理念保存会话历史以便恢复与追溯。提供 Windows/macOS/Linux 安装包，亦可经 Homebrew 安装；模型接入以 API key 或本地 Ollama 配置。采用 Apache License 2.0。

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

- 统一入口管理云 API（OpenAI/Anthropic/Gemini/DeepSeek 等）与本地 Ollama 模型
- 完整 MCP 支持：Resources/Prompts/Tools、StreamableHTTP/SSE/Stdio 传输与 DeepLink 一键安装
- 兼容 Agent Skills 规范，可从文件夹/ZIP/URL 安装并与 Claude Code、Cursor 等工具互导
- ACP agent 集成与消息应用远程控制会话

## 适用场景

- 在一个桌面应用中同时使用多个云模型与本地 Ollama 模型对话
- 通过 MCP 与 Skills 扩展出文档处理、代码审查等任务能力
- 离开电脑时用 Telegram/飞书等远程操控桌面 AI 会话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  DeepChat - Open-Source Local-First AI Agent Desktop Client
> L5:  DeepChat is an open-source, local-first AI agent desktop client with rich agent capabilities, designed around the T
> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 6402 --> 6463
    line [6409, 6410, 6407, 6409, 6412, 6414, 6413, 6417, 6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443, 6442, 6440, 6442, 6445, 6446, 6450, 6454, 6457, 6458]
```

2026-11-24 6,409 → 2026-12-23 6,458（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `caf49fe62b76` · [字段定义](../../DATASET.md)*
