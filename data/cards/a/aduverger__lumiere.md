# aduverger/lumiere

⭐ 54 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aduverger/lumiere) · [官网](https://lumiere.computer) · 个人维护

**面向 coding agent 用户的终端 diff 审查工具，支持双向评论线程**

Lumiere 是一个 Rust 编写的终端 diff 查看器，用于在 diff 中直接与编码 agent 协作审查代码：可在任意行选中并发表评论，agent 通过 lumiere thread reply 命令回复后内容实时显示在同一线程内。支持工作区改动、提交区间、GitHub PR（--pr）与多仓库工作区，原生支持 Git 与 Jujutsu VCS。可自动检测运行的终端/多路复用器（tmux、Zellij、Kitty、iTerm2 等）并附着到 Claude Code、Codex、Pi、Antigravity 等 agent；无 agent 时评论队列输出到 stdout。提供安装脚本、Homebrew、Cargo、Herdr 插件等多种安装方式。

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

- diff 内双向审查线程：评论、agent 实时回复、resolve/reopen 跟踪
- 多仓库工作区审查，跨仓库批量发送队列评论
- 原生 Git 与 Jujutsu 支持，自动检测终端/多路复用器并附着运行中的 coding agent
- GitHub PR 审查（--pr/--detect-pr）与堆叠提交逐步审查（--stacked）

## 适用场景

- 在终端里让 Claude Code/Codex 等 coding agent 根据我的行级评论修改代码
- 审查 GitHub PR 或特性分支的提交区间
- 在包含多个仓库的工作区里统一发送审查意见

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Lumiere is a fast, terminal diff viewer for reviewing code with your coding agent. Comment on any line and read the
> L172: - **Agent discovery:** Lumiere detects your terminal or multiplexer (Rex, Herdr Core (`hc`), Herdr TUI, tmux, Zell
> L186: Run `lumiere skill setup` to install the built-in `lumiere` agent skill into detected coding agents (Claude Code, 

## 星数曲线

```mermaid
xychart-beta
    title "aduverger/lumiere 星数(近 17 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 60
    line [4, 6, 7, 8, 12, 24, 26, 31, 33, 37, 41, 44, 47, 50, 55, 54, 54]
```

2026-12-13 4 → 2027-01-02 54（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c1ff2f410217` · [字段定义](../../DATASET.md)*
