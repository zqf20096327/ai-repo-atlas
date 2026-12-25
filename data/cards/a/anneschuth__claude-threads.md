# anneschuth/claude-threads

⭐ 49 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/anneschuth/claude-threads) · [官网](https://claude-threads.run) · 个人维护

**让团队在 Slack/Mattermost 聊天中协作运行 Claude Code 的机器人**

将 Claude Code 会话接入团队聊天平台：@机器人提问即在本地机器上启动真实 Claude Code 会话，输出、diff、任务列表、权限确认实时流入聊天线程，团队成员通过回复和 emoji 反应共同引导会话。支持多工作区并发会话、git worktree 隔离、频道共享记忆、定时例程与消息触发器，提供 9 个 MCP 工具让 Claude 读写聊天平台。会话运行在用户自己的机器与本地 checkout 上，依赖已有的 Claude Pro/Max 订阅或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code 会话实时流式输出到 Slack/Mattermost 线程
- emoji 反应式权限审批（default/auto/bypass 三档）
- !invite 邀请协作，commit 自动加 Co-Authored-By 署名
- 定时例程 !routine 与消息触发器 !watch

## 适用场景

- 团队协作引导 AI 结对编程会话
- 自托管 Mattermost 环境下接入 Claude Code
- 代码不能出内网时在本地运行聊天驱动的 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **Run Claude Code from your team's chat.** The bot lives on your machine, next to your checkout and your local tool
> L30: 2. It spawns a real Claude Code session in a working directory on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "anneschuth/claude-threads 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-19", "2026-12-25"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-11-26 48 → 2026-12-25 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7b124f916b5c` · [字段定义](../../DATASET.md)*
