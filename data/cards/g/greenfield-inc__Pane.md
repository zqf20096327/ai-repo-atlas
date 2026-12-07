# greenfield-inc/Pane

⭐ 710 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**面向开发者的多 CLI 编码 agent 并行管理终端工具**

终端优先的开源 AI agent 管理器：任何能在终端运行的编码 agent（如 Claude Code、Codex、Cursor Agent、Aider）无需插件或 SDK 即可在其中运行，支持多 agent 并行、git worktree 自动创建与清理、审批队列、密钥托管、cron 定时任务与状态提示。提供 macOS/Windows/Linux 桌面应用与自托管 Remote Pane，可从桌面或手机浏览器管理远程机器上的 agent，支持 npm/pnpm/pipx 等多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 无关：终端可运行的 CLI agent 零集成接入
- 自动管理 git worktree，实现多 agent 并行隔离
- 审批队列、密钥管理与 to-do/loop 定时任务机制
- Remote Pane 自托管，支持手机/桌面远程控制 agent

## 适用场景

- 在同一界面并行管理多个编码 agent 与分支
- 从手机远程查看和审批 agent 的执行请求
- 按 cron 计划运行夜间自动巡检任务
- 跨多台机器通过 Tailscale 交接开发任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Run any coding agent, on any OS, from desktop or phone.
> L71: Pane manages AI coding agents without replacing them. If it runs in a terminal, it runs in Pane — instantly, with z
> L92: |**Remote Pane**|Run panes, worktrees, terminals, files, git state, and approval prompts on a self-hosted remote ma

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 567 --> 723
    line [580, 607, 614, 616, 620, 626, 628, 630, 657, 661, 662, 667, 669, 668, 671, 677, 681, 684, 686, 689, 696, 702, 706, 707, 710, 710]
```

2026-11-07 580 → 2026-12-07 710（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `be7a02802be8` · [字段定义](../../DATASET.md)*
