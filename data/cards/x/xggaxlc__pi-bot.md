# xggaxlc/pi-bot

⭐ 5 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/xggaxlc/pi-bot) · 个人维护 · 中文 README

**自托管多智能体平台：在自己的机器上长期运行一队 AI Bot**

Pi-Bot 是在本地机器上运行多个持久化 AI Agent（Bot）的自托管平台。每个 Bot 拥有独立人格文件（SOUL.md）、三层记忆、技能、主备模型和隔离工作区；支持任务委派与子代理派生、基于 SQLite 的持久化运行时（重启后任务不丢失）、SSH 远程执行池、MCP 服务器接入与 QuickJS 脚本沙箱。安装需 Node.js 24+、npm 与 git，从源码构建 Web UI 后以 npm start 启动，提供移动优先的 Web UI/PWA 与 CLI，需自行配置模型 API key 或本地推理服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bot 一等公民：人格、三层记忆（L1 事实/L2 FTS5 检索/L3 主题与日志）、隔离工作区
- 持久化运行时：消息、任务、审批、定时计划存于 SQLite，重启后从中恢复
- 任务委派与子代理：assign_task 异步派活、spawn_subagent 派生私有子代理
- 工具可出浏览器：SSH 共享远程机器池、MCP 服务器、QuickJS codemode 沙箱

## 适用场景

- 在自己服务器上长期跑一队各有分工的 AI 助手并互相委派任务
- 需要重启不丢任务、不丢审批状态的无人值守 agent 运行
- 让 Bot 通过 SSH 在远程机器上执行命令并回传文件
- 手机上通过 PWA 随时查看任务板和对话进度

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted platform for running a small team of long-lived AI agents on your own machine.
> L7: Pi-Bot is not another chat window wrapped around a single system prompt. Every agent — a **Bot** — has its own perso
> L9: Built on the Pi agent ecosystem (`@earendil-works/pi-*`), Hono, and SQLite. It runs on Node.js, stores all state in 

## 星数曲线

```mermaid
xychart-beta
    title "xggaxlc/pi-bot 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-16 3 → 2026-12-21 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a791c15d2170` · [字段定义](../../DATASET.md)*
