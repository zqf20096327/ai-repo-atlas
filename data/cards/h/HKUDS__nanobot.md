# HKUDS/nanobot

⭐ 50,662 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/HKUDS/nanobot) · [官网](https://nanobot.wiki) · 组织维护 · 中文 README

**轻量级自托管个人 agent 工作区，网页/终端/聊天应用接入 AI 模型**

基于单个 Python 网关与 WebUI 的自托管个人 agent 工作区，支持浏览器、终端 TUI、单发 CLI 及 15+ 聊天应用（Telegram、Discord、Slack、飞书、微信等）接入。网关内存占用约 149 MiB，支持 8 个并行会话、四窗格分组、流中排队与跨会话 @ 引用。通过 Settings→Models 配置云厂商、OAuth 订阅或本地模型服务器，支持 MCP 工具、图像生成、记忆、定时任务与触发器。部署提供 Docker Compose、systemd、LaunchAgent 与 Render。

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

- 单一 Python 网关（约 149 MiB）支撑 8 路并行会话与四窗格工作台
- WebUI/TUI/CLI 多接口共享同一网关与历史记录
- 接入 15+ 聊天应用渠道，支持 MCP 工具与图像生成
- 支持记忆与 Dream、定时任务与触发器、远程 SSH 访问

## 适用场景

- 在浏览器中并行管理多个 AI 会话完成日常工作
- 把个人 agent 接入 Telegram/Discord/微信等聊天渠道
- 自托管部署到服务器并通过 SSH 远程访问

## 场景标签

`Agent 框架` `AI 助手` `聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L29: A fast, self-hosted workspace for getting real work done with AI models—from your browser, terminal, or the chat ap
> L101: 1. Open **Settings → Models** and add a model preset (OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Codex/Copil
> L137: - **Interfaces:** WebUI Guide · CLI & TUI Reference · ACP Integration · 15+ Chat Apps (Telegram, Discord, Slack, F

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/nanobot 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 49985 --> 50723
    line [50046, 50067, 50084, 50106, 50130, 50154, 50189, 50210, 50233, 50252, 50272, 50290, 50326, 50366, 50399, 50416, 50442, 50471, 50492, 50527, 50551, 50564, 50587, 50622, 50662, 50662]
```

2026-11-12 50,046 → 2026-12-11 50,662（+616）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `23013c693586` · [字段定义](../../DATASET.md)*
