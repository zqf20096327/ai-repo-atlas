# goldmar/openclaw-code-agent

⭐ 50 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/goldmar/openclaw-code-agent) · [官网](https://www.npmjs.com/package/openclaw-code-agent) · 个人维护

**把 OpenClaw 聊天变成编码 agent 会话的控制插件**

面向 OpenClaw 用户的插件，将 Claude Code、Codex、OpenCode 作为受管后台会话运行，提供计划审批、会话生命周期管理、隔离 git worktree、合并与 PR 跟进及目标循环。用户从 Telegram、Discord 等 OpenClaw 渠道发起任务，按按钮批准计划后在同一线程获得合并分支或 PR。安装依赖 OpenClaw 2026.10.1，Node 版本有下限要求，Codex 会话需本地 Codex CLI 0.156.1 或更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Claude Agent SDK、Codex App Server、OpenCode server API 三种原生协议接入同一控制面
- worktree 隔离与 merged/released 生命周期状态及安全清理
- 会话支持挂起、恢复、分叉、中断与 Gateway 重启后恢复
- agent_sessions/agent_output/agent_stats 显示状态、输出、时长与美元成本

## 适用场景

- 从 Telegram/Discord 聊天发起编码任务并在同一线程审批计划与合并
- 多个编码 agent CLI 共享统一的审批、路由与通知管线
- 隔离 worktree 中执行代码修改并跟进 PR 流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `openclaw-code-agent` (OCA) turns your OpenClaw chat into a control room for real coding agents. Claude Code, Codex,
> L21: - **Multiple harnesses, one control plane**. Claude Code, Codex, and OpenCode share the same tools, routing, notifi

## 星数曲线

```mermaid
xychart-beta
    title "goldmar/openclaw-code-agent 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-12-07"]
    y-axis "stars" 45 --> 51
    line [46, 49, 50, 50]
```

2026-11-07 46 → 2026-12-07 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `21dcb856b960` · [字段定义](../../DATASET.md)*
