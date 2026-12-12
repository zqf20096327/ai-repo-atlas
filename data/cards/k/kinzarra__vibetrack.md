# kinzarra/vibetrack

⭐ 13 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kinzarra/vibetrack) · [官网](https://youtube.com/shorts/adng8U3lMTw) · 个人维护

**Mac 本地看板：调度 Claude Code 代理执行仓库任务**

运行在 macOS 本地的任务看板与调度器，面向使用 Claude Code 的开发者。后台调度器按计划执行周期任务，一次性任务进入 Backlog/To do/In progress/Review/Done 看板队列，由多个代理在各自 git worktree 分支上并行处理，完成后进入人工 Review 面板查看 diff，可退回代理继续会话或经合并队列合并。支持并发槽位、订阅用量限额的暂停与自动续跑、合并冲突交还代理处理。通过 uv 运行，依赖本机已登录的 Claude Code 与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 看板队列调度多个 Claude Code 代理并行执行仓库任务
- 每次运行使用独立 git worktree，人工 Review 后经合并队列合并
- 订阅用量限额时任务自动暂停并在重置后按序续跑
- 本地 Web 仪表盘（FastAPI/HTMX）与 MCP 服务器、CLI

## 适用场景

- 把重复性仓库维护任务交给代理按日程自动执行
- 用看板管理一组代理并行处理开发任务并逐个审核
- 将代理产出的分支统一排队合并，冲突自动退回代理

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A local task tracker for people who work with Claude Code. It runs entirely
> L14: > Early prototype: the run engine, a CLI, a local web dashboard and an MCP

## 星数曲线

```mermaid
xychart-beta
    title "kinzarra/vibetrack 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4 --> 14
    line [5, 11, 13, 13]
```

2026-12-04 5 → 2026-12-12 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fbbd437e2f90` · [字段定义](../../DATASET.md)*
