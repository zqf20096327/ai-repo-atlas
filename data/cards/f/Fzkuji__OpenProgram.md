# Fzkuji/OpenProgram

⭐ 667 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Fzkuji/OpenProgram) · [官网](https://openprogram.io/) · 个人维护 · 中文 README

**开源 agent harness：agent 即 Python 程序，可自编程与编排**

OpenProgram 是一个以 Python 程序形式编写 agent 的开源 harness：模型调用通过 self(...) 表达，分支、重试与校验以普通代码组织，每次模型/函数调用作为可检查、可回放的图节点；agent 可向自身类写入新方法作为下一轮可调用工具。提供桌面 App（聊天、文件、终端、内置浏览器、computer use）、CLI、Web UI 与 TUI，支持接入外部 agent（Claude Code、Codex、Gemini CLI 等）与 300+ 模型服务商及本地模型，含定时任务、Telegram/Discord/Slack/WeChat 消息接入。AGPL-3.0 许可。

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

- agent 以 Python 程序表达，分支/重试/校验为普通代码
- agent 可向自身写入新方法，下一轮成为可调用工具
- 每次模型与函数调用为可检查、分支、回放的图节点
- 桌面 App/CLI/Web/TUI 多形态工作区，支持 300+ 模型服务商

## 适用场景

- 用 Python 编写带分支与校验的 agent 工作流
- 在同一界面中运行和管理多个外部编码 agent
- 通过定时任务与消息渠道运行常驻 agent
- 让 agent 操作桌面应用、浏览器页面与远程 VM

## 场景标签

`GUI 自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Agents program anything. Workflows, apps with AI inside, and the agents themselves. An open-source agent harness wh
> L57:  Agents are Python programs Branches, retries and checks are ordinary code; <code>self(...)</code> is a model call.
> L65:  Any model 300+ providers and local models; several keys per provider, switched automatically at a limit.

## 星数曲线

```mermaid
xychart-beta
    title "Fzkuji/OpenProgram 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 385 --> 692
    line [415, 410, 411, 413, 419, 435, 443, 449, 454, 461, 465, 474, 482, 484, 487, 481, 482, 489, 568, 634, 652, 655, 663, 665, 667, 667]
```

2026-12-04 415 → 2027-01-02 667（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eabceb7f83c9` · [字段定义](../../DATASET.md)*
