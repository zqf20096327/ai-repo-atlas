# Someblueman/hydra

⭐ 30 · C · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Someblueman/hydra) · 个人维护

**并行编排多个编码 agent 会话的终端任务控制台**

基于 tmux ≥3.0 与 git worktree 的 POSIX CLI 工具，为每个任务创建独立分支、工作目录与终端会话（head），并提供原生 C TUI（Work/Inbox/Hosts/Stats 四屏）监控 agent 对话与工作流。支持通过 SSH 在远程主机上启动远程 heads 与工作流，提供计划提案-审批-验证-合并的流程，审批前不执行任何运行。规划本身不调用模型，由普通 agent 经 CLI 撰写提案。运行于 macOS/Linux，无 daemon、数据库或云账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务独立的分支+worktree+tmux 会话（head）隔离并行工作
- 原生 C TUI 四屏任务控制台，含 Inbox 就地审批
- 通过 SSH 编排远程主机上的 agent heads 与工作流
- 计划提案-审批-验证-本地合并的落地流程

## 适用场景

- 在同一仓库并行运行多个编码 agent 任务
- 通过 SSH 在多台主机上分发和监控 agent 工作
- 以审批制流程让 agent 提交经验证的改动

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Hydra coordinates coding agents across local projects and remote SSH hosts. Give
> L90: Headless agents: **Antigravity (`agy`), Cursor Agent, OpenCode, Claude Code,
> L249: replay <run-id>` to check recorded scheduling choices. Planning does not call a

## 星数曲线

```mermaid
xychart-beta
    title "Someblueman/hydra 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-04 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bea59dc6c777` · [字段定义](../../DATASET.md)*
