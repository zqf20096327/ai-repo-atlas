# HKUDS/nanobot

⭐ 50,874 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/HKUDS/nanobot) · [官网](https://nanobot.wiki) · 组织维护 · 中文 README

**自托管个人 AI agent 工作区：浏览器/终端/聊天应用接入模型**

以单个轻量 Python 网关与自研 WebUI 构成的自托管工作区，支持在浏览器、终端 TUI、CLI 单发命令以及 15+ 聊天应用（Telegram、Discord、Slack、飞书、微信、WhatsApp、Email 等）中使用模型完成任务。WebUI 支持四窗格并行会话、流中排队与跨会话 @ 引用；提供记忆、定时任务与触发器、图像生成、MCP 工具预设、Python SDK 与远程 SSH 访问。安装要求 Python 3.11+ 及云服务商、OAuth 订阅或本地模型服务器之一。MIT 许可，由 HKUDS 团队维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 20,389 位贡献者
- 涨星:近 1 天 **+47**(自 20261016 起算)
- 安装:pypi 包 `nanobot-ai` 月下载 47,015
- 平台:WEB · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- WebUI 四窗格并行会话、流中排队与跨会话 @mentions
- WebUI/TUI/CLI 单发命令共享同一网关与历史
- 接入 15+ 聊天应用通道（Telegram/Discord/Slack/飞书/微信等）
- 支持记忆、定时任务与触发器、图像生成与 MCP 工具预设

## 适用场景

- 在浏览器或终端里并行运行多个 AI 会话处理任务
- 把 agent 接入 Telegram/Discord/飞书等聊天应用
- 通过 SSH 在远程服务器上自托管网关并本地访问

## 场景标签

`AI 助手` `聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L29: A fast, self-hosted workspace for getting real work done with AI models—from your browser, terminal, or the chat ap
> L101: 1. Open **Settings → Models** and add a model preset (OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Codex/Copil
> L137: - **Interfaces:** WebUI Guide · CLI & TUI Reference · ACP Integration · 15+ Chat Apps (Telegram, Discord, Slack, F

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/nanobot 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 50169 --> 50938
    line [50233, 50252, 50272, 50290, 50326, 50366, 50399, 50416, 50442, 50471, 50492, 50527, 50551, 50564, 50587, 50622, 50662, 50688, 50709, 50730, 50743, 50771, 50782, 50833, 50856, 50874]
```

2026-11-21 50,233 → 2026-12-20 50,874（+641）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `af720e018143` · [字段定义](../../DATASET.md)*
