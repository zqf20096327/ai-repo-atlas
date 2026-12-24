# colinhacks/frizz

⭐ 43 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/colinhacks/frizz) · [官网](https://www.npmjs.com/package/frizz) · 个人维护

**给开发者用的本地 AI 编码 agent 管理控制台**

Frizz 是一个运行在 localhost 上的浏览器界面，用于集中管理多个 AI 编码 agent 会话：左侧项目栏、中间线程面板，线程按 Queue/Running/Snoozed 等状态分带。每个 agent 以分离后台进程运行，关掉浏览器线程仍在。支持的 agent 包括 Claude Code、Codex（自带副本并驱动用户的订阅登录）、OpenCode、Antigravity 及 Gemini CLI、Cursor 等 ACP agent。功能含代答卡片、评论、线程暂停、常驻目标、GitHub issue/PR 转 thread、CI/PR 监视。无自有模型，不做工作流自动化，本地运行无遥测。需 Node 22.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 同仓并行：Claude Code、Codex、OpenCode、Antigravity 及 ACP agent（Gemini CLI、Cursor、Copilot CLI）
- agent 以分离后台进程运行，关闭浏览器/重启后线程仍在并可重连
- 结构化提问卡片（字母选项）、待办清单与掩码输入框
- 常驻 Goal 重发、Snooze 定时唤醒、内置 CI/PR 监视

## 适用场景

- 同时开多个编码 agent 会话并集中查看进度，免去轮询终端
- 从 GitHub issue/PR 一键批量创建 agent 线程
- 对暂停等待人工决策的 agent 线程做点击式代答
- 给长时间任务设置常驻目标（如跑到 CI 通过）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L40: Frizz is a browser tab and the agent CLIs you already pay for. It brings no model of its own, automates none of you
> L45: - 🤖 **Claude Code, Codex, OpenCode and Antigravity.** Pick the agent per thread and run them against the same repo 
> L147: > No. It drives Claude Code, Codex, OpenCode, Antigravity or another ACP agent on your machine, under your own acc

## 星数曲线

```mermaid
xychart-beta
    title "colinhacks/frizz 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31 --> 44
    line [32, 33, 34, 36, 37, 39, 40, 41, 42, 43, 43]
```

2026-11-25 32 → 2026-12-24 43（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2de0fedad0a9` · [字段定义](../../DATASET.md)*
