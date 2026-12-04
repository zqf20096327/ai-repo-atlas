# anneschuth/claude-threads

⭐ 48 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/anneschuth/claude-threads) · [官网](https://claude-threads.run) · 个人维护

**在 Slack/Mattermost 中运行 Claude Code 会话的团队聊天机器人**

将 Claude Code 会话接入团队聊天平台的机器人：bot 运行在用户自己的机器上，会话的输出、diff、任务列表与权限提示实时流式进入 Slack 或 Mattermost 线程，团队成员通过回复与 emoji 反应协作控制会话。支持多工作区、每线程独立会话、多账号池、emoji 权限审批、git worktree 隔离、频道记忆、定时任务与事件触发，提供 9 个聊天操作 MCP 工具。需 Bun/Node 与 Claude Code CLI，支持 Slack 与自托管 Mattermost。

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

- 会话实时流式输出到聊天线程，含工具调用、diff、任务列表与权限提示
- 支持 Slack 与自托管 Mattermost 多工作区，每线程一个独立会话
- emoji 反应审批工具使用（default/auto/bypass 三种权限模式）
- 9 个带护栏的聊天 MCP 工具（发文件、读线程、DM 等）

## 适用场景

- 团队在聊天频道里协作驱动 Claude Code 修复 bug 或改代码
- 代码不能离开本地环境的团队（会话在本机运行）
- 使用自托管 Mattermost、云助手无法接入的场景

## 场景标签

`编码 Agent` `聊天机器人` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L17: **Run Claude Code from your team's chat.** The bot lives on your machine, next to your checkout and your local tool
> L30: 2. It spawns a real Claude Code session in a working directory on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "anneschuth/claude-threads 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-12-04"]
    y-axis "stars" 44 --> 49
    line [46, 45, 46, 47, 48, 48]
```

2026-11-01 46 → 2026-12-04 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `dde55c6d93d8` · [字段定义](../../DATASET.md)*
