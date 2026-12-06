# prometeucorp/prometeu

⭐ 66 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/prometeucorp/prometeu) · [官网](https://prometeu.co) · 个人维护

**让开发者并行运行多个 CLI 编码 agent 的桌面管理端**

基于 Tauri 的 macOS/Linux 桌面应用，用于并行运行 Claude Code、Codex、Cursor CLI 和 Antigravity 四种编码 agent：每个任务在独立的 git worktree 中执行，避免多个 agent 编辑同一 checkout；内置统一/分栏 diff 审查、暂存、提交、冲突修复等 Git 视图，以及编辑器、终端、浏览器预览、MCP 服务器、插件与技能。支持从 Linear/GitHub issues 与 PR 启动工作区、本地 token 与成本统计、远程 webhook 监管。各 provider 使用用户自己的账号计费；不提供沙箱隔离。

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

- 为每个任务创建独立 git worktree，实现多 agent 并行且互不冲突
- 内置可视化 diff 审查、暂存、提交与合并冲突修复
- 接入 Linear/GitHub issues 与 PR 作为任务来源，并展示 PR 状态通知
- 本地记录 token 与成本明细，支持按周期与工作区过滤

## 适用场景

- 同时在多个终端里跑多个编码 agent 互不干扰
- 在提交前以图形化 diff 审查 agent 的改动
- 从 GitHub issue 直接发起一个隔离工作区任务
- 按工作区统计各 agent 的 token 与费用消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2: Run Claude Code, Codex, Cursor CLI and Antigravity agents in parallel — each in its own git worktree, with built-in 
> L24: - Prometeu is free and open source under the MIT license. Each provider uses
> L31: - **Parallel workspaces:** isolated worktrees, many repositories and a desk that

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fa62d7b0c732` · [字段定义](../../DATASET.md)*
