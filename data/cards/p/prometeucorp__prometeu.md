# prometeucorp/prometeu

⭐ 67 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/prometeucorp/prometeu) · [官网](https://prometeu.co) · 组织维护

**并行运行多个编程 Agent 的开源桌面应用，带 worktree 隔离与 diff 审查**

基于 Tauri 的 macOS/Linux 桌面应用，用于在同一界面并行运行 Claude Code、Codex、Cursor CLI、Antigravity 四种编程 Agent：每个任务在独立 git worktree 中执行以避免编辑冲突，提供可视化 diff 审查、暂存与合并冲突修复，内置编辑器、终端、浏览器预览、MCP 服务器、插件与技能。用户须自行安装并登录各 Agent CLI，费用由各自账号承担。Windows 已停止维护，Linux 仅保留 Chat 模式。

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

- 并行运行 Claude Code、Codex、Cursor CLI、Antigravity 四种 Agent
- 每个任务独立 git worktree，隔离并行改动
- 可视化 diff 审查、staging、提交与合并冲突修复
- 本地记录 token 与费用统计，支持按周期与工作区过滤

## 适用场景

- 同时给多个编程 Agent 派活而不互相覆盖代码
- 提交合并前可视化审查 Agent 的改动
- 按工作区统计各 Agent 的 token 与费用消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2: Run Claude Code, Codex, Cursor CLI and Antigravity agents in parallel — each in its own git worktree, with built-in 
> L18: - Run agents in parallel. It is not necessary to move between many terminals.
> L108: 1. **Connect an agent.** Install Claude Code, Codex, Cursor CLI or Antigravity

## 星数曲线

```mermaid
xychart-beta
    title "prometeucorp/prometeu 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-23", "2026-12-24"]
    y-axis "stars" 65 --> 68
    line [67, 66, 67, 67]
```

2026-11-25 67 → 2026-12-24 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7cc30987dca7` · [字段定义](../../DATASET.md)*
