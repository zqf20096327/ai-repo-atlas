# Fzkuji/OpenProgram

⭐ 655 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**开源 agent harness：以 Python 程序形式编写与运行 AI agents**

OpenProgram 是一个 agent harness，核心机制是把 agents 表示为 Python 程序：分支、重试与校验是普通代码，self(...) 是模型调用；agent 可向自身类写入新方法作为下一轮可调用的工具，每次模型/函数调用是可检查、分支和重放的图节点。提供桌面 App（聊天、文件、终端、内置浏览器、computer use）、CLI、web UI 与 TUI，支持调度任务、Telegram/Discord/Slack/WeChat 接入，并在同一界面接入 Claude Code、Codex、Gemini CLI 等外部 agents。声明支持 300+ providers 与本地模型，多 key 限额自动切换。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agents 即 Python 程序，self(...) 为模型调用，agent 可自写方法扩展工具
- 对话按图结构组织，节点可检查、分支与重放，子 agent 在独立分支返回结果
- 桌面 App/CLI/Web/TUI 多形态工作区，内置浏览器与 computer use
- 300+ providers 与本地模型接入，多 key 自动切换

## 适用场景

- 用 Python 代码编写带分支与校验的 agent 工作流
- 在一个工作区中同时运行自己的 agents 与 Claude Code、Codex 等外部 agents
- 通过定时任务让 agents 在后台持续运行并经 Telegram/Discord 等交互
- 从终端或 SSH 在服务器上以 CLI 方式运行 agents

## 场景标签

`GUI 自动化` `工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L57:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L62:  Your other agents, too Claude Code, Codex, Gemini CLI, OpenCode, Goose and others answer in the same chats, on thi

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 378 --> 680
    line [403, 405, 411, 415, 410, 411, 413, 419, 435, 443, 449, 454, 461, 465, 474, 482, 484, 487, 481, 482, 489, 568, 634, 652, 655]
```

2026-11-29 403 → 2026-12-28 655（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9e4a67cdb7e3` · [字段定义](../../DATASET.md)*
