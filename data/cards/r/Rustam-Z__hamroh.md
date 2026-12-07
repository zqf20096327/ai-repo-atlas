# Rustam-Z/hamroh

⭐ 56 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Rustam-Z/hamroh) · 个人维护

**在 Telegram 上运行完全自有的持久 AI 伴侣的代理框架**

hamroh 是一个基于 Claude Code CLI 构建的 AI 代理框架，在用户自己的 Telegram 中运行持久助手：具备 git 跟踪的文件式记忆、定时任务、子代理后台研究、自我反思并提议规则供主人批准。通过 MCP 接入 GitHub、Jira 等外部工具，支持技能手册（SKILL.md）、系统提示覆盖与 Web 通道扩展。记忆、日志、凭据均留在本地。架构为单轮串行引擎，长任务会阻塞其他会话。需 Docker 或 Python 3.11+ 与 Claude 订阅/API 令牌。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- git 跟踪的 markdown 文件记忆，重启后保留，主人可共同维护
- 每日自我反思：回顾错误并提议新规则供批准
- 通过 plugins.json 接入任意 MCP 服务器（stdio 或 HTTP/SSE）
- 可选 Web API 通道，同一机器人可从自建网站访问

## 适用场景

- 在 Telegram 群里拥有一个记得上下文、会定时提醒的私人助手
- 让助手后台执行定时研究任务并汇报结果
- 通过 MCP 把 GitHub/Jira/日历接入自己的助手
- 在自己的网站上嵌入同一个 Telegram 机器人对话入口

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  hamroh is a framework for running your own persistent AI companion on Telegram — one you fully own, control, can ex
> L7: **hamroh** runs a persistent AI assistant in your Telegram. Not a chatbot — an agent that has memory, runs scheduled
> L29: * Install the Claude Code CLI

## 星数曲线

```mermaid
xychart-beta
    title "Rustam-Z/hamroh 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-07 55 → 2026-12-07 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f089036d201f` · [字段定义](../../DATASET.md)*
