# Fzkuji/OpenProgram

⭐ 652 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**开源 Agent Harness：让 Agent 以 Python 程序形式运行与自编程**

提供桌面应用与 CLI 两种形态的工作区，将 Agent 表示为 Python 程序：模型调用通过 self(...) 完成，分支、重试与校验以普通代码组织，每次模型/函数调用记录为可检查、可分支、可重放的图节点。Agent 可向自身类写入新方法作为后续可调用工具。支持接入外部 Agent（Claude Code、Codex、Gemini CLI 等）、驱动桌面应用与浏览器、定时任务常驻运行，并通过 Telegram/Discord/Slack/WeChat 收发消息。许可为 AGPL-3.0。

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

- Agent 即 Python 程序：self(...) 为模型调用，分支与重试是普通代码
- Agent 可向自身类写入新方法，下一轮成为可调用工具
- 每次调用为图节点，可检查、分支、重放；子 Agent 在独立分支工作
- 支持 300+ 提供商与本地模型，同一密钥可配多个并自动切换

## 适用场景

- 用 Python 代码编排带校验的 LLM 工作流
- 在一个工作区同时接入与管理 Claude Code、Codex 等多个外部 Agent
- 通过 Telegram/Slack 等聊天工具远程操作本机 Agent 与定时任务

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L57:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L62:  Your other agents, too Claude Code, Codex, Gemini CLI, OpenCode, Goose and others answer in the same chats, on thi

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 369 --> 677
    line [394, 403, 405, 411, 415, 410, 411, 413, 419, 435, 443, 449, 454, 461, 465, 474, 482, 484, 487, 481, 482, 489, 568, 634, 652]
```

2026-11-28 394 → 2026-12-27 652（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5cdacdff2576` · [字段定义](../../DATASET.md)*
