# seira-bot/seira

⭐ 120 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/seira-bot/seira) · [官网](https://seira.bot) · 组织维护

**把多个 AI 编码代理当作机器人团队在聊天应用中统一运行与审批**

Seira 是一款 Windows/Linux/macOS 桌面应用（Electron），把本机已安装的 30+ 代理引擎（Claude Code、Codex、Gemini、Cursor、GitHub Copilot 等）作为聊天中的机器人运行，复用用户已有的登录与订阅，不新建账号。每个机器人有独立名称、指令、模型与工作目录，支持群聊与任务交接、审批卡片（危险步骤先确认）、定时与 webhook 自动化、记忆与 SKILL.md 技能、语音回复、手机端配对审批。本地优先：127.0.0.1 的 harness 服务器托管全部代理进程。仍处早期开发，版本迭代频繁。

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

- 将 30+ 代理引擎（ACP 与 OpenAI 兼容端点）统一接入一个聊天应用
- 审批卡片：shell 命令、文件修改等危险步骤需用户允许
- 本地优先：harness 服务器运行于 127.0.0.1，聊天与密钥留在本机
- 支持 MCP 服务器、CLI/CI 无头运行与服务器（npm/Docker）部署

## 适用场景

- 把已有的 Claude Code/Codex 等订阅集中到一个聊天界面统一派活
- 机器人执行命令前需要人工审批确认
- 手机上远程回答审批并发起新任务
- 在 VPS 上自托管代理服务器并通过手机配对

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Seira is a free, open source desktop app for Windows and Linux.
> L56:  Bots run on the agent programs on your computer: Claude Code, Codex, Gemini, Cursor, GitHub Copilot, and more.
> L68:  One small harness server on <code>127.0.0.1</code> owns every agent process. Chats and keys stay on your computer.

## 星数曲线

```mermaid
xychart-beta
    title "seira-bot/seira 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 13 --> 129
    line [22, 24, 31, 36, 40, 47, 64, 70, 84, 89, 94, 97, 100, 104, 107, 108, 109, 111, 113, 115, 117, 119, 120]
```

2026-11-22 22 → 2026-12-18 120（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `57ee39985827` · [字段定义](../../DATASET.md)*
