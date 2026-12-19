# lucianodiisouza/harnaissance

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/lucianodiisouza/harnaissance) · [官网](https://apps.oprimo.dev) · 个人维护

**自托管的 coding agent 编排器：把任务分派给 Claude Code 等执行**

用 Rust 编写的开源自托管 coding agent 编排器，定位类似 Coolify 的一键部署方式：可装在 VPS 或本地运行。核心机制：为任务创建隔离的 git worktree，打包精简上下文（规则文件、仓库地图、任务相关文件）以节省 token，运行 Claude Code CLI 完成任务，按 harn.toml 配置的检查命令验证，失败时仅回传压缩错误并续用同一会话重试（默认 3 次）。带看板 Web 界面管理多项目卡片队列、优先级与 epic 分组，每次运行记录 JSONL 日志（token、成本、工具调用），并提供 harn eval 基线评测套件。当前版本尚未包含队列、planner 与 VPS 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- git worktree 隔离执行任务，检查失败自动压缩错误重试
- 上下文打包：规则文件+增量仓库符号索引地图（上限 32 KiB）
- 看板管理多项目卡片、优先级、epic 分组与并行 worker（默认 2）
- JSONL 运行日志记录 token/成本/工具调用，附 harn eval 评测套件

## 适用场景

- 在本地或 VPS 上批量并行运行多个 coding agent 任务
- 通过看板管理 AI 编码任务的队列、审查与合并
- 对比 harn 版本变更对固定任务集的 token 与成本影响

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: **harness + renaissance.** An open source, self-hosted orchestrator for coding agents, in the spirit of Coolify: one
> L15: 1. Creates a git worktree for the task on a new branch, `harn/<slug>`, under `.harn/worktrees/`.
> L17: 3. Runs the official Claude Code CLI in the worktree: `claude -p --output-format json --append-system-prompt <conte

## 星数曲线

```mermaid
xychart-beta
    title "lucianodiisouza/harnaissance 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 39
    line [3, 12, 15, 16, 17, 18, 19, 20, 30, 34, 36]
```

2026-12-03 3 → 2026-12-19 36（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `39c6fa98ac8d` · [字段定义](../../DATASET.md)*
