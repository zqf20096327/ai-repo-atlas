# T0ha/camelot

⭐ 32 · Elixir · GPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/T0ha/camelot) · [官网](https://camelotai.tech) · 个人维护

**自托管后台运行 Claude Code 等 coding agent 的任务调度台**

开源 agent harness，把 Claude Code、Codex、Kimi Code、Antigravity 四类 CLI agent 跑在独立容器中，通过看板（todo→planning→executing→pr→done 六阶段）管理任务：agent 先写计划等人批准，再执行并开 PR，可自动处理 reviewer 评论与 CI 失败。支持 GitHub Issues 同步、按订阅额度调度、工具白名单、WebSocket 实时输出流。技术栈为 Elixir/Phoenix/Ash，需 PostgreSQL，提供 Cloud beta 与自托管两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent CLI 运行在独立容器，按订阅限额调度
- Human-in-the-loop：先出计划待批准，未经 review 不合并
- 看板工作流 + GitHub Issues 同步 + PR 合并自动完结任务
- 工具白名单与按项目自定义 prompt 模板

## 适用场景

- 把 coding agent 从本机搬到服务器后台跑 GitHub Issue
- 团队用看板并行调度多个 coding agent 任务
- 自托管场景下控制代码不离开自有基础设施

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: 🏰 Camelot AI is an open-source agent harness that runs Claude Code, Codex, Kimi Code and
> L20: Antigravity on your GitHub issues, each in its own container. It schedules runs around
> L44: - **GitHub-native** — Sync issues as tasks, track PRs, monitor CI checks. Tasks auto-complete when PRs merge.

## 星数曲线

```mermaid
xychart-beta
    title "T0ha/camelot 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 23 --> 33
    line [24, 25, 26, 27, 28, 29, 31, 32, 32]
```

2026-11-29 24 → 2026-12-28 32（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c01523bc04af` · [字段定义](../../DATASET.md)*
