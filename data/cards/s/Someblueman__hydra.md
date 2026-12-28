# Someblueman/hydra

⭐ 30 · C · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Someblueman/hydra) · 个人维护

**为并行 AI 编码会话提供 tmux+git worktree 管理的 CLI 工具**

Hydra 是一个 POSIX 兼容的命令行工具，封装 tmux（≥3.0）与 git worktree，将每个任务隔离为独立的 head（分支+工作目录+tmux 会话），并提供原生 C TUI（Work/Inbox/Hosts/Stats 四屏）监控各编码 agent 的会话与对话。支持通过 agent profile 启动本地与 SSH 远程主机上的 head，提供 plan 提案-审批-执行-合并的工作流与验证门。运行于 macOS/Linux，无需 daemon、数据库或云账户；交互式 head 需 tmux，headless 执行可不用。安装脚本会检查 Git/tmux/PATH 缺失情况。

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

- 以 head 为单位隔离并行任务：分支+worktree+tmux 会话
- 通过 agent profile 启动多种编码 agent（Claude Code、Codex、Cursor Agent、OpenCode 等）
- plan 工作流：agent 提案、用户审批确切修订版、验证后本地合并
- 通过 SSH 管理远程主机机群（fleet），支持远程 head 与工作流

## 适用场景

- 在多个分支上并行运行多个编码 agent 互不干扰
- 从统一 TUI 监控本地与远程主机上的 agent 会话
- 要求 agent 先提交计划、经审批后再执行并合并变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Native mission control for coding agents, worktrees, and remote fleets.**
> L9: Hydra coordinates coding agents across local projects and remote SSH hosts. Give
> L90: Headless agents: **Antigravity (`agy`), Cursor Agent, OpenCode, Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "Someblueman/hydra 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-28"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-29 29 → 2026-12-28 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `965afd199cf7` · [字段定义](../../DATASET.md)*
