# kinzarra/vibetrack

⭐ 13 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kinzarra/vibetrack) · [官网](https://youtube.com/shorts/adng8U3lMTw) · 个人维护

**macOS 本地任务板：调度并编排 Claude Code 代理执行仓库任务**

完全在 Mac 本地运行的任务跟踪与编排工具：周期性任务由后台调度器执行，一次性任务交给 Claude Code 会话，每次运行留有状态与摘要。核心机制包括看板式队列（Backlog/To do/In progress/Review/Done）、每个 git 仓库运行在独立 worktree、订阅用量限制达到后自动暂停并在重置后继续、Review 面板支持批准/要求修改/评论，以及自动合并队列处理冲突。依赖已登录的 Claude Code、uv 与 git，经 LaunchAgent 常驻。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 看板队列按优先级与并发槽位调度代理任务（默认 4 workers）
- 每个运行使用独立 git worktree，多仓库并行不冲突
- 订阅用量限制触发自动暂停，重置后同会话续跑
- Review 面板含 diff 查看与自动 merge queue

## 适用场景

- 把重复性仓库维护任务排成定时任务交给代理执行
- 用看板管理多个 Claude Code 代理并行开发不同任务
- 人工审核代理产出后一键合并或退回修改

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local task tracker for people who work with Claude Code. It runs entirely
> L14: > Early prototype: the run engine, a CLI, a local web dashboard and an MCP
> L103: - **To do** is the queue. The scheduler hands its tasks to agents by itself,

## 星数曲线

```mermaid
xychart-beta
    title "kinzarra/vibetrack 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-31"]
    y-axis "stars" 4 --> 14
    line [5, 11, 13, 13]
```

2026-12-04 5 → 2026-12-31 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `00ba7a552ed3` · [字段定义](../../DATASET.md)*
