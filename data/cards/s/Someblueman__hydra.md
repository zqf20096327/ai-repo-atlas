# Someblueman/hydra

⭐ 30 · C · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Someblueman/hydra) · 个人维护

**为开发者并行管理多个 AI 编码会话的 tmux/git worktree CLI**

基于 tmux ≥3.0 与 git worktree 的 POSIX 命令行工具，为每个任务创建独立分支、工作目录与终端会话（称为 head），并通过原生 C TUI（Work/Inbox/Hosts/Stats 四屏）监控本地与远程 SSH 主机上的编码 agent 会话。支持Antigravity、Cursor Agent、OpenCode、Claude Code、Codex、Pi 等无头 agent 配置文件，提供计划提议-审批-验证落地的 workflow 机制；无守护进程、数据库或云账户，规划功能本身不调用模型。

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

- 为每个任务生成隔离的 branch+worktree+tmux 会话
- 支持远程 SSH 主机上的 agent 会话编排与 fleet 管理
- 计划提议、审批门禁与验证后合并的工作流机制
- 原生 C TUI 四屏：Work、Inbox、Hosts、Stats

## 适用场景

- 在多个分支上并行运行 AI 编码任务而不互相干扰
- 通过 SSH 在多台主机上批量调度编码 agent
- 对 agent 产出做人工审批、验证与受控合并

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Hydra coordinates coding agents across local projects and remote SSH hosts. Give
> L51: - **Run coding agents across your fleet.** Select agent profiles and task prompts,
> L87: Headless agents: **Antigravity (`agy`), Cursor Agent, OpenCode, Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "Someblueman/hydra 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-27"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-28 29 → 2026-12-27 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ecaebef9f564` · [字段定义](../../DATASET.md)*
