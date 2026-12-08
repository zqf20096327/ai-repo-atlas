# HKUDS/nanobot

⭐ 50,622 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/HKUDS/nanobot) · [官网](https://nanobot.wiki) · 组织维护 · 中文 README

**自托管的轻量个人 AI agent 工作区（WebUI/终端/聊天应用）**

以单个轻量 Python 网关为核心的 AI agent 工作区，用户通过 WebUI、终端 TUI/CLI 或 15+ 聊天应用（Telegram、Discord、Slack、飞书、微信、WhatsApp 等）与 agent 交互；支持四个窗格并行多会话、流中排队、跨会话 @ 引用上下文、MCP 工具与预设、记忆、定时任务与触发器。模型来源支持云服务商、OAuth 订阅或本地模型服务器；可远程 SSH 访问与后台网关运行；部署方式包括 Docker Compose、systemd、LaunchAgent 与 Render。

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

- 单 Python 网关（约 149 MiB）支撑 WebUI 与 TUI 共享会话历史
- 四窗格并行多会话、流中排队、跨会话 @mentions
- 接入 15+ 聊天应用频道，支持 MCP 预设与图像生成
- 部署方式覆盖 Docker Compose、systemd、LaunchAgent、Render

## 适用场景

- 自托管一个可从浏览器或终端访问的个人 agent 工作区
- 把 agent 接入 Telegram/Discord/微信/飞书等聊天应用
- 在多窗格中并行管理多个 agent 会话任务
- 用本地模型服务器离线运行个人 agent

## 场景标签

`AI 助手` `聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L29: A fast, self-hosted workspace for getting real work done with AI models—from your browser, terminal, or the chat ap
> L101: 1. Open **Settings → Models** and add a model preset (OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Codex/Copil
> L137: - **Interfaces:** WebUI Guide · CLI & TUI Reference · 15+ Chat Apps (Telegram, Discord, Slack, Feishu, WeChat, Wha

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/nanobot 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 49868 --> 50652
    line [49933, 49995, 50018, 50046, 50067, 50084, 50106, 50130, 50154, 50189, 50210, 50233, 50252, 50272, 50290, 50326, 50366, 50399, 50416, 50442, 50471, 50492, 50527, 50551, 50564, 50587, 50587]
```

2026-11-08 49,933 → 2026-12-08 50,587（+654）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `31d0e946b553` · [字段定义](../../DATASET.md)*
