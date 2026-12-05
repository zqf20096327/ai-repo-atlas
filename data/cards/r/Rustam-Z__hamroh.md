# Rustam-Z/hamroh

⭐ 56 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Rustam-Z/hamroh) · 个人维护

**在 Telegram 上运行自有的持久 AI 助手框架**

hamroh 是在 Telegram 运行持久 AI 助手的框架：通过 Claude Code CLI 子进程作为推理引擎，提供基于 git 追踪 markdown 的跨重启记忆、cron/一次性定时任务、每日自我反思并提出规则修订、浏览器自动化（headless Chromium）、网页搜索与视觉读图。技能以 SKILL.md 文件添加，工具与 MCP 通过 plugins.json 以 stdio 或 HTTP/SSE 接入，支持 Web 渠道并行对话。引擎单轮串行处理，长任务会阻塞其他会话。提供 Docker Compose 或 Python 3.11+ 两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件记忆与规则经 git 追踪，跨重启保留且可人工编辑
- 每日自我反思机制：复查错误并提出新规则供所有者批准
- 通过 plugins.json 接入任意 MCP 服务器（GitHub/Jira/Notion 等）
- 无头 Chromium 浏览器操作与后台子代理定时任务

## 适用场景

- 在 Telegram 群里养一个长期记忆、可定时执行研究任务的私人助手
- 把 GitHub/Jira/日历/邮箱等工具接入自己的 Telegram bot
- 通过网页渠道在自己的站点接入同一 bot

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  hamroh is a framework for running your own persistent AI companion on Telegram — one you fully own, control, can ex
> L7: **hamroh** runs a persistent AI assistant in your Telegram. Not a chatbot — an agent that has memory, runs scheduled
> L100: Web API  ─┴→  Engine (buffer + debounce)  →  Claude worker  →  claude process

## 星数曲线

```mermaid
xychart-beta
    title "Rustam-Z/hamroh 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-05"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-02 55 → 2026-12-05 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d4224aa47ee7` · [字段定义](../../DATASET.md)*
