# ThinkInAIXYZ/deepchat

⭐ 6,466 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**开源本地优先的 AI Agent 桌面客户端，支持 MCP/Skills/ACP**

基于 Electron 的跨平台 AI 桌面客户端，将云端 API 与本地 Ollama 模型、MCP 工具、可安装 Skills、ACP agent 与消息应用远程控制整合在同一应用中。会话遵循 Tape.systems 理念：保留进程与请求上下文，使工具调用与结果可恢复、可追溯。提供 Windows/macOS/Linux 安装包，采用 Apache License 2.0，数据本地存储并支持网络代理与界面加密预留。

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

- 支持 MCP（Resources/Prompts/Tools、多种 transport、一键安装）与 ACP agent 集成
- Skills 可从文件夹/ZIP/URL 安装，并与 Claude Code、Codex、Cursor 等工具互导入导出
- 可从 Telegram、飞书、QQBot、Discord、微信 iLink 远程控制会话
- 支持数十家云模型服务商与本地 Ollama 统一管理

## 适用场景

- 在桌面端统一使用云端与本地大模型对话并调用工具
- 给 agent 安装领域 Skills 做代码审查、文档、PDF/PPT 处理
- 离开电脑时通过 Telegram/飞书继续操控桌面会话
- 管理本地 Ollama 模型下载与部署而无需命令行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,
> L90:  - Select DeepChat, ACP, and remote-capable agents from one model-like entry point
> L105: - 🌐 **Multiple Cloud LLM Provider Support**: DeepSeek, OpenAI, Moonshot/Kimi, Grok, Gemini, Anthropic, and more

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 6408 --> 6471
    line [6414, 6413, 6417, 6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443, 6442, 6440, 6442, 6445, 6446, 6450, 6454, 6457, 6458, 6462, 6464, 6466, 6466]
```

2026-11-29 6,414 → 2026-12-28 6,466（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `9df03882c4c9` · [字段定义](../../DATASET.md)*
