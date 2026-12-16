# HKUDS/nanobot

⭐ 50,771 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/HKUDS/nanobot) · [官网](https://nanobot.wiki) · 组织维护 · 中文 README

**自托管的轻量个人 AI agent 工作台（WebUI/TUI/聊天渠道）**

nanobot 提供一个自托管的 AI agent 工作区，以单个 Python 网关加 WebUI 组成，支持浏览器、终端 TUI、单次 CLI 及接入 Telegram、Discord、Slack、飞书、微信等 15+ 聊天应用。多会话并行、中途排队、跨会话 @ 引用上下文，附带记忆、定时任务与 MCP 工具预设。需 Python 3.11+ 并配置云端、OAuth 订阅或本地模型服务；支持 SSH 远程访问、Docker Compose/systemd/LaunchAgent 自托管部署。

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

- 单 Python 网关（约 149 MiB）承载 WebUI 与 TUI，支持 8 路并行会话
- 接入 15+ 聊天应用（Telegram、Discord、Slack、飞书、微信等）
- 提供记忆、定时任务/触发器、MCP 预设与图像生成能力
- 支持 SSH 远程访问与 Docker Compose、systemd、LaunchAgent 部署

## 适用场景

- 在聊天软件里接入一个自托管的个人 AI 助手
- 在浏览器工作台中并行管理多个 agent 会话
- 在远程服务器上部署并通过 SSH/WebUI 访问

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L29: A fast, self-hosted workspace for getting real work done with AI models—from your browser, terminal, or the chat ap
> L101: 1. Open **Settings → Models** and add a model preset (OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Codex/Copil
> L137: - **Interfaces:** WebUI Guide · CLI & TUI Reference · ACP Integration · 15+ Chat Apps (Telegram, Discord, Slack, F

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/nanobot 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 50066 --> 50835
    line [50130, 50154, 50189, 50210, 50233, 50252, 50272, 50290, 50326, 50366, 50399, 50416, 50442, 50471, 50492, 50527, 50551, 50564, 50587, 50622, 50662, 50688, 50709, 50730, 50743, 50771]
```

2026-11-17 50,130 → 2026-12-16 50,771（+641）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3642fd707ab6` · [字段定义](../../DATASET.md)*
