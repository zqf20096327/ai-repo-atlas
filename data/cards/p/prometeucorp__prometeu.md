# prometeucorp/prometeu

⭐ 66 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/prometeucorp/prometeu) · [官网](https://prometeu.co) · 组织维护

**并行运行多个编码 agent 的桌面应用，带 git worktree 隔离与 diff 审查**

基于 Tauri 的 macOS/Linux 桌面应用，用于在同一界面并行运行 Claude Code、Codex、Cursor CLI 和 Antigravity 四类编码 agent。核心机制：为每个任务创建隔离的 git worktree，避免多个 agent 编辑同一 checkout；内置可视化 diff 审查（统一/分栏、暂存、提交、冲突修复）、编辑器、终端、MCP 服务器与会话恢复。各 agent 使用用户自己的账号计费。Windows 已停止更新（最后版本 v0.45.0），Linux 仅保留 Chat 模式。默认分析上报关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务独立 git worktree 隔离，支持并行 agent
- 内置可视化 git diff 审查与合并冲突修复
- 支持 Linear/GitHub issue 与 PR 过滤并启动工作区
- 本地 token 与成本统计，分析上报默认关闭

## 适用场景

- 在多个终端之间切换改为单界面并行调度编码 agent
- 多个 agent 同时改同一仓库时用 worktree 隔离改动
- 提交前可视化审查 agent 生成的代码变更
- 按周期和 workspace 追踪 agent 用量与成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2: Run Claude Code, Codex, Cursor CLI and Antigravity agents in parallel — each in its own git worktree, with built-in 
> L31: - **Parallel workspaces:** isolated worktrees, many repositories and a desk that
> L112: 1. **Connect an agent.** Install Claude Code, Codex, Cursor CLI or Antigravity

## 星数曲线

```mermaid
xychart-beta
    title "prometeucorp/prometeu 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-21", "2026-12-05", "2026-12-06"]
    y-axis "stars" 62 --> 68
    line [63, 64, 66, 67, 66, 66]
```

2026-11-01 63 → 2026-12-06 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6b706a54670c` · [字段定义](../../DATASET.md)*
