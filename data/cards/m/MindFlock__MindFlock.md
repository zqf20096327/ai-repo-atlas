# MindFlock/MindFlock

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/MindFlock/MindFlock) · [官网](https://mindflock.ai) · 个人维护

**把工单队列自动变成 AI 编码 agent 会话的本地编排器**

桌面/本地服务器应用：将 Jira、Linear、GitHub Issues、Shortcut、Asana 中分配给你的工单自动启动为 agent 会话，每个会话运行在独立 git worktree 与分支上，默认不提交/推送/合并，需人工确认。内置 MCP 提供工具供 agent 协作，捆绑 44 个 agent CLI（TOML 定义），支持浏览器、手机、语音操作，无遥测、无云端服务，服务器默认监听 127.0.0.1。需 Python 3.12+、tmux、git 与一个 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工单自动启动为带 git worktree 的 agent 会话，默认零提交推送
- 捆绑 44 个 agent CLI，任意其他 CLI 一个 TOML 文件即可接入
- MCP 提供 53 个工具实现多 agent 协作与任务拆分
- 无遥测、无云服务，本地运行并可开启 tailnet 模式

## 适用场景

- 让分配到我的 Jira/Linear 工单自动生成 agent 会话并产出 PR
- 在同一界面并行管理多个 AI 编码会话并逐个审查合并
- 本地无云端依赖地编排 Claude Code、Codex 等多个 agent CLI

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L57: **MindFlock runs AI agents for you, several at once, side by side.** Each
> L93: ### 🔌 Any agent CLI, as data
> L174: - **Not a service.** Nothing runs in a MindFlock cloud; there is no account.

## 星数曲线

```mermaid
xychart-beta
    title "MindFlock/MindFlock 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-13", "2026-12-14", "2026-12-24", "2026-12-28"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 17, 17]
```

2026-11-29 15 → 2026-12-28 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a7a92d9b449d` · [字段定义](../../DATASET.md)*
