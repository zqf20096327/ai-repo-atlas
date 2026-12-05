# greenfield-inc/Pane

⭐ 710 · TypeScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**终端优先的开源 AI 编码 agent 并行管理器**

一个 agent 无关的 AI 编码 agent 管理工具：任何能在终端运行的 CLI agent（Claude Code、Codex、Cursor Agent、Aider 等）零集成即可放入 Pane，提供会话管理、git worktree 自动创建/清理/rebase、跨仓库编排的 Pane Chat、自托管 Remote Pane（桌面/手机/浏览器控制）、审批队列、secrets 管理、定时任务 Loops、机器资源监控等。提供桌面安装包与 npm/pnpm/pipx 安装方式，AGPL-3.0 许可。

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

- agent 无关：终端可运行即可接入，无需插件/SDK
- git worktree 全流程自动化（创建、清理、rebase）
- Remote Pane：自托管远程机，桌面/浏览器/手机控制
- 审批队列、secrets 卡片、cron 式 Loops 定时任务

## 适用场景

- 在同一界面并行运行和管理多个 AI 编码 agent
- 用 git worktree 隔离跑多 agent 而不手敲命令
- 从手机远程查看和批准服务器上 agent 的操作
- 给团队或个人项目设置定时的夜间 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L71: Pane manages AI coding agents without replacing them. If it runs in a terminal, it runs in Pane — instantly, with z
> L92: |**Remote Pane**|Run panes, worktrees, terminals, files, git state, and approval prompts on a self-hosted remote ma
> L94: |**Agent-Operable CLI**|Pane ships with `runpane agent-context`, `runpane repos add`, and `runpane panes create`, s

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 567 --> 723
    line [596, 580, 607, 614, 616, 620, 626, 628, 630, 657, 661, 662, 667, 669, 668, 671, 677, 681, 684, 686, 689, 696, 702, 706, 707, 710]
```

2026-11-02 596 → 2026-12-05 710（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `583ba0e81074` · [字段定义](../../DATASET.md)*
