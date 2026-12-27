# anneschuth/claude-threads

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/anneschuth/claude-threads) · [官网](https://claude-threads.run) · 个人维护

**把 Claude Code 接入 Slack/Mattermost 频道的团队协作机器人**

一个自托管的开源聊天机器人：在 Slack 或 Mattermost 频道 @ 提及 Claude 后，它在本机项目文件夹启动 Claude Code 会话并以线程形式流式展示过程，团队成员可回复引导、批准工具调用与计划。提供会话命令（权限/预算/worktree）、定时例程、事件触发、频道共享记忆、多账号轮换、多 workspace 服务，以及与 Claude Code 插件、MCP 服务器的兼容。安装依赖 Bun 1.2.21+ 或 Node 22+ 及已登录的 Claude Code。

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

- 在 Slack/Mattermost 线程中运行并展示 Claude Code 会话，支持多人共同参与
- 自然语言定时例程与事件触发（!routine / !watch）
- 频道共享记忆与按仓库的会话记忆（!remember / !memory）
- GitHub PR 跟踪、git worktree 隔离、会话预算与花费上限

## 适用场景

- 团队在既有聊天频道里协作驱动 Claude 修改代码
- 夜间定时让 Claude 持续跟进迁移或检查任务
- 多名成员共同监督并批准 AI 的工具调用与计划

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L15: **Work on code with Claude, together, in your team chat.** Mention Claude in a Slack or Mattermost channel and it g
> L17: claude-threads is free and open source. It runs on your own machine and uses the Claude subscription or API key you
> L117: - **Claude Code**, signed in with a subscription or an API key - check with `claude --version`

## 星数曲线

```mermaid
xychart-beta
    title "anneschuth/claude-threads 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-19", "2026-12-26", "2026-12-27"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-28 48 → 2026-12-27 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `32d7386a92fc` · [字段定义](../../DATASET.md)*
