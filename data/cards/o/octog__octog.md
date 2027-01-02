# octog/octog

⭐ 19 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/octog/octog) · 个人维护 · 中文 README

**Rust 编写的个人 Agent 运行时：管理 agent 执行生命周期与恢复**

octog 是用 Rust 编写的 Agent Runtime，管理 agent 运行的执行生命周期、权限、资源锁、人工审批、状态持久化与崩溃恢复。能力来自可插拔引擎：ACP Engine（运行 Claude Code、Codex CLI 等外部 agent 进程）或直接调用模型的 ModelProviderEngine。状态存于 SQLite，任务通过状态机推进，提供 HTTP Task API、Watchdog SSE 流与 Inbox，附带 octog-supervisor 做有界升级与回滚。目前状态为 unreleased，无预编译二进制，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ACP Engine 与 ModelProviderEngine 暴露同一组 Ports，可互换切换
- SQLite 持久化任务状态，崩溃后 Executing 记录交人工处理、不自动重试
- 资源锁以 BEGIN IMMEDIATE 批量获取，WaitingApproval 时释放锁
- octog-supervisor 提供有界升级运行与最多一次回滚

## 适用场景

- 为 Claude Code / Codex CLI 等 agent 进程提供持久化执行与崩溃恢复
- 需要人工审批与资源锁的 agent 任务编排
- 通过 HTTP API 以任务生命周期方式管理后台 agent 运行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: octog is an **Agent Runtime** written in Rust: it owns the execution lifecycle, permissions, resource locks, human a
> L121: > The Task API is a **persistent lifecycle API**, not a chat entry point. `POST /api/tasks`

## 星数曲线

```mermaid
xychart-beta
    title "octog/octog 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 20
    line [4, 12, 14, 15, 19, 19]
```

2026-12-21 4 → 2027-01-02 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9b2d6900c2f3` · [字段定义](../../DATASET.md)*
