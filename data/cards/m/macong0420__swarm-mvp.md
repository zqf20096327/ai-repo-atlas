# macong0420/swarm-mvp

⭐ 6 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/macong0420/swarm-mvp) · 个人维护 · 中文 README

**在并行 Git worktree 中规划并执行编码任务的多 agent 编排 CLI**

本地优先的 CLI 工具：planner 将一个请求拆分为任务 DAG，多个 worker 在各自隔离的 worktree 与分支中并发执行，通过验收命令（含基线验收）判定结果，通过的任务按依赖顺序合并到集成分支，由用户自行审查合并。支持按任务类型路由到不同模型与预算、断点续跑、成本上限、SQLite 事件溯源状态回放，并提供本地可视化配置页与运行监控页。运行模型生成的命令且非 OS 沙箱，建议在 Docker/VM 中使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- planner/worker 分工：请求拆为任务 DAG 并在隔离 worktree 并发执行
- 验收命令门控与基线验收，区分回归与既有失败
- 按任务类型路由不同 provider/模型/端点/密钥与预算
- append-only SQLite 事件日志驱动 status/runs/logs/viz/replay/resume

## 适用场景

- 把一个大改动拆成独立子任务并行让多个模型干活
- 对每个编码任务的产出跑真实验收命令后再合并
- 需要控制成本上限并断点续跑长任务编排

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Swarm is a local-first CLI for planning and executing coding tasks in parallel Git worktrees. A planner splits a req
> L26: - **Multiple providers and keys.** Planner, worker, integration fix and each task route can use a different provide
> L31: - **Event-sourced state.** One append-only SQLite log drives `status`, `runs`, `logs`, `viz`, replay and resume.

## 星数曲线

```mermaid
xychart-beta
    title "macong0420/swarm-mvp 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-11-30 3 → 2026-12-25 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f9cb59c407d3` · [字段定义](../../DATASET.md)*
