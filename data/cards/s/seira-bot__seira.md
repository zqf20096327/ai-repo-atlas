# seira-bot/seira

⭐ 119 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/seira-bot/seira) · [官网](https://seira.bot) · 组织维护

**把 Claude Code、Codex 等 20+ AI agent 以 bot 团队形式放进一个聊天应用**

免费开源的桌面应用（Windows/Linux/macOS 安装包），把本机已有的 agent 程序（Claude Code、Codex、Gemini、Cursor、GitHub Copilot 等 30+ 引擎）作为 bot 团队在单一聊天界面运行。每个 bot 有独立名称、指令、模型与文件夹，支持群聊、任务交接、审批卡片、定时自动化、SKILL.md 技能与记忆。架构为 React/Electron 前端加本地 127.0.0.1 harness 服务器，统一各引擎协议为 SSE 事件流并记录 NDJSON。服务器端提供 npm 包与 Docker 镜像，手机端 App 用于远程审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个聊天界面运行 30+ 引擎，可混搭引擎与模型
- 审批卡片机制：shell 命令、文件编辑等风险步骤需允许或拒绝
- 本地优先：harness 服务器运行在 127.0.0.1，聊天与密钥留在本机
- 支持 MCP 服务器接入、无头 CLI 与 CI 脚本调用

## 适用场景

- 把已有订阅的 agent 程序组成团队协同干活
- 手机上远程审批 bot 的风险操作
- 自托管服务器部署 bot 团队供多人使用
- 用定时任务或 webhook 自动启动 bot 例程

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L8: It runs more than 20 AI agents, such as Claude Code, Codex, and Gemini, as a team of bots in one chat.
> L56:  Bots run on the agent programs on your computer: Claude Code, Codex, Gemini, Cursor, GitHub Copilot, and more.
> L190: Seira has more than 30 engines. Install an agent program and sign in, or add an API key.

## 星数曲线

```mermaid
xychart-beta
    title "seira-bot/seira 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 13 --> 128
    line [22, 24, 31, 36, 40, 47, 64, 70, 84, 89, 94, 97, 100, 104, 107, 108, 109, 111, 113, 115, 117, 119]
```

2026-11-22 22 → 2026-12-17 119（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `22e6e49906d2` · [字段定义](../../DATASET.md)*
