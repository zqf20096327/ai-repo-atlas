# cloud-shuttle/drover

⭐ 56 · Go · MIT · 推送 2026-11-21 · [GitHub](https://github.com/cloud-shuttle/drover) · 组织维护

**面向开发者的多 AI 编码 Agent 并行任务编排器**

Drover 是基于 Go 的持久化工作流编排器，将项目任务拆解为依赖图，并行调度最多 16 个 AI 编码 agent 执行。以 DBOS 作为工作流引擎（开发默认 SQLite，生产用 PostgreSQL），提供崩溃后从检查点恢复、指数退避重试、git worktree 隔离工作区、AIMD 背压伸缩与 OpenTelemetry 可观测性。通过可插拔接口接入 Claude Code、Codex、Amp、OpenCode 及自带的 Drover Code agent。需 Go 1.26 与已认证的编码 agent。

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

- 并行运行 4-16 个 AI 编码 agent，按任务依赖图调度
- DBOS 持久化执行：崩溃后 drover resume 从检查点恢复
- 每个 agent 在独立 git worktree 中工作，按任务提交合并
- 内置 OpenTelemetry 追踪/指标与 Grafana 面板

## 适用场景

- 把 epic 级项目拆成子任务交给多个 agent 并行完成
- 长时间批量任务需要崩溃恢复与断点续跑
- 多人协作环境下的任务看板与进度追踪

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: Drover is a durable workflow orchestrator that runs multiple AI coding agents in parallel to complete your entire p
> L102: Drover supports multiple AI coding agents through a pluggable interface:

## 星数曲线

```mermaid
xychart-beta
    title "cloud-shuttle/drover 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-12-10", "2026-12-11"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-11-12 54 → 2026-12-11 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d9e2bec092ad` · [字段定义](../../DATASET.md)*
