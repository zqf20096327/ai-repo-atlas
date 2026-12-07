# HKUDS/nanobot

⭐ 50,587 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/HKUDS/nanobot) · [官网](https://nanobot.wiki) · 组织维护 · 中文 README

**自托管个人 AI agent 工作区：浏览器/终端/聊天应用中运行**

nanobot 提供一个轻量 Python 网关与 WebUI，用户可在浏览器、终端（TUI/单次 CLI）及 Telegram、Discord、Slack、微信、飞书等 15+ 聊天应用中与 AI 模型对话和执行任务。支持并行多会话（四窗格八并发）、流中排队、跨会话 @ 引用、记忆、定时任务与触发器、MCP 预设、图像生成。需 Python 3.11+ 及云模型服务、OAuth 订阅或本地模型服务器；支持 Docker Compose、systemd、LaunchAgent 自托管与 SSH 远程访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- 单 Python 网关（约 149 MiB）驱动 WebUI 与 TUI，四窗格八并发会话
- 接入 15+ 聊天应用（Telegram/Discord/Slack/微信/飞书等）
- 支持 MCP 预设、记忆与定时任务/触发器
- 提供 Python SDK、Docker Compose/systemd/LaunchAgent 部署方式

## 适用场景

- 在已有聊天应用中接入自托管的个人 AI 助手
- 在浏览器工作台中并行管理多个 AI 会话并跨会话引用上下文
- 通过 SSH 在远程服务器上运行并从本地访问

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L29: A fast, self-hosted workspace for getting real work done with AI models—from your browser, terminal, or the chat ap
> L101: 1. Open **Settings → Models** and add a model preset (OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Codex/Copil
> L137: - **Interfaces:** WebUI Guide · CLI & TUI Reference · 15+ Chat Apps (Telegram, Discord, Slack, Feishu, WeChat, Wha

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/nanobot 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 49201 --> 50713
    line [49327, 49933, 49995, 50018, 50046, 50067, 50084, 50106, 50130, 50154, 50189, 50210, 50233, 50252, 50272, 50290, 50326, 50366, 50399, 50416, 50442, 50471, 50492, 50527, 50551, 50564, 50587]
```

2026-11-07 49,327 → 2026-12-07 50,587（+1,260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8b8e9c72fa71` · [字段定义](../../DATASET.md)*
