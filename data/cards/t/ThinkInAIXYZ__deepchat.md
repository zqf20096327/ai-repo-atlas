# ThinkInAIXYZ/deepchat

⭐ 6,469 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**本地优先的开源 AI Agent 桌面客户端，连接云端与本地模型**

跨平台桌面应用，将云 API 与本地 Ollama 模型、MCP 工具、可安装 Skills、ACP 兼容 agent 运行时及长时间运行会话整合在同一应用中。会话遵循 Tape.systems 理念，保留可恢复、可追踪的工作历史与 token 预算检查。支持从 Telegram、飞书、QQBot、Discord、微信 iLink 远程控制会话，提供搜索扩展、Artifacts 渲染、多窗口多标签架构。基于 Apache License 2.0，Windows/macOS/Linux 提供安装包，Linux 依赖 glibc 2.38。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入主流云 LLM 与本地 Ollama 模型管理
- MCP 全支持（Resources/Prompts/Tools、多传输方式、DeepLink 一键安装）
- Skills 可安装/导入/导出，兼容 Claude Code、Codex、Cursor 等工具
- 支持从 Telegram/飞书/QQBot/Discord/微信 iLink 远程控制会话

## 适用场景

- 在一个桌面应用中同时使用云端 API 与本地模型对话
- 通过 MCP 和 Skills 扩展 AI 助手完成代码审查、文档处理等任务
- 离开电脑时用消息应用远程操控桌面上的 agent 会话
- 无需命令行管理 Ollama 模型下载与部署

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  DeepChat is an open-source, local-first AI agent desktop client with rich agent capabilities, designed around the T
> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,
> L105: - 🌐 **Multiple Cloud LLM Provider Support**: DeepSeek, OpenAI, Moonshot/Kimi, Grok, Gemini, Anthropic, and more

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6418 --> 6473
    line [6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443, 6442, 6440, 6442, 6445, 6446, 6450, 6454, 6457, 6458, 6462, 6464, 6466, 6469, 6468, 6469]
```

2026-12-03 6,422 → 2027-01-01 6,469（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `90fcb7a7d202` · [字段定义](../../DATASET.md)*
