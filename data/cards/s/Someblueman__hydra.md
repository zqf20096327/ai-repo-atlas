# Someblueman/hydra

⭐ 30 · C · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Someblueman/hydra) · 个人维护

**为开发者在本地与远程主机并行编排 AI 编码代理会话**

Hydra 是一个 POSIX shell 编写的 CLI 工具，配合原生 C TUI，通过包装 tmux（≥3.0）与 git worktree 管理并行 AI 编码任务（"heads"），每个 head 拥有独立分支、工作目录和终端会话。支持以 agent profile 启动 Claude Code、Codex、Cursor Agent 等无头代理，提供 plan 提议/审批/落地的工作流、收件箱审批、diff 审查与验证门。可注册 SSH 主机组成 fleet，在远程执行远程 heads 与工作流。安装需 Git、Make 与 C99 编译器；fleet 需 pkg-config 与 JSON-C。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 git worktree + tmux 会话为单位创建隔离 head，可并行切换
- 支持 Claude Code、Codex、Cursor Agent、OpenCode、Antigravity、Pi 等无头代理 profile
- plan 提议-审批-验证-本地合并的落地流程，计划本身不调用模型
- 通过 SSH 注册主机组成 fleet，支持远程 heads、工作流与任务放置

## 适用场景

- 在多个分支上同时让不同 AI 编码代理跑任务
- 通过收件箱审批和验证门审查代理产出再合并
- 在多台 SSH 主机上集中管理远程编码代理任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Native mission control for coding agents, worktrees, and remote fleets.**
> L9: Hydra coordinates coding agents across local projects and remote SSH hosts. Give
> L83: Headless agents: **Antigravity (`agy`), Cursor Agent, OpenCode, Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "Someblueman/hydra 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-11-30", "2026-12-21"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-22 28 → 2026-12-21 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5803a85323db` · [字段定义](../../DATASET.md)*
