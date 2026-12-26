# aduverger/lumiere

⭐ 44 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/aduverger/lumiere) · [官网](https://lumiere.computer) · 个人维护

**在 diff 视图中与编码 agent 双向交互的终端代码评审工具**

Rust 编写的终端并排 diff 查看器（TUI），供开发者在评审代码时与编码 agent 交互：在任意行选区或 hunk 上发起评论线程，工具将文件、行号与代码上下文发送给仓库内运行的编码 agent，其 Markdown 回复实时显示在查看器中。支持工作区改动、分支、commit 范围、GitHub PR 及多仓库工作区，原生支持 Git 与 Jujutsu，可自动检测终端/复用器环境并附加到 pi、Claude Code、Codex 等编码 agent；无 agent 时评论可排队并输出到 stdout。需 Rust 1.97.1+ 构建，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 diff 内与编码 agent 进行双向评审线程（Markdown、排队批量发送、resolve/reopen）
- 自动检测 Rex/Herdr/tmux/Zellij/cmux/Kitty/iTerm2/Seance 等终端并附加运行中的编码 agent
- 多仓库工作区评审，可一次向多个仓库发送排队评论
- 支持 GitHub PR（--pr）与逐 commit 评审（--stacked），原生 Git 与 Jujutsu

## 适用场景

- 在终端里逐 hunk 评审分支改动并直接向编码 agent 提问
- 评审 GitHub PR 时与 agent 在同一界面讨论代码
- 多仓库 monorepo 工作区中批量提交评审意见

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Lumiere is a fast, side-by-side terminal diff viewer for reviewing code with your coding agent. Comment on any line
> L166: - **Agent discovery:** Lumiere detects your terminal or multiplexer (Rex, Herdr Core (`hc`), Herdr TUI, tmux, Zell
> L180: Run `lumiere skill setup` to install the built-in `lumiere` agent skill into detected coding agents (Claude Code, 

## 星数曲线

```mermaid
xychart-beta
    title "aduverger/lumiere 星数(近 12 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 48
    line [4, 6, 7, 8, 12, 24, 26, 31, 33, 37, 41, 44]
```

2026-12-13 4 → 2026-12-26 44（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e41fe628ecdc` · [字段定义](../../DATASET.md)*
