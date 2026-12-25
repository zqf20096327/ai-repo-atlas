# aduverger/lumiere

⭐ 41 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/aduverger/lumiere) · [官网](https://lumiere.computer) · 个人维护

**在终端 diff 中直接与编码 agent 双向讨论的审查工具**

Rust 编写的终端 TUI diff 查看器，支持 Git 与 Jujutsu 仓库，可打开工作区改动、提交区间、GitHub PR 与多仓库工作区。核心机制是在 diff 中对任意行发起评论线程，将文件、行号与代码上下文发送给正在运行的编码 agent（Claude Code、Codex、pi、Antigravity 等），并以 Markdown 形式在查看器内实时显示回复；无 agent 时评论可排队输出到 stdout。安装方式含安装脚本、Homebrew、Cargo 等，要求 Rust 1.97.1+（Cargo 安装时）。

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

- diff 内联双向 agent 评论线程，支持排队批量发送与 resolve/reopen
- 自动检测终端/多路复用器（tmux、Zellij、Kitty 等）并附着到运行中的编码 agent
- 多仓库工作区审查，跨仓库一次发送全部排队评论
- GitHub PR 审查（--pr/--detect-pr）与逐提交审查（--stacked）

## 适用场景

- 在终端里对照 diff 向编码 agent 提出代码修改意见并读取回复
- 审查 GitHub PR 并与 GitHub viewed-file 状态同步
- 在包含多个仓库的工作区统一走查分支改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Lumiere is a fast, side-by-side terminal diff viewer for reviewing code with your coding agent. Comment on any line
> L166: - **Agent discovery:** Lumiere detects your terminal or multiplexer (Rex, Herdr Core (`hc`), Herdr TUI, tmux, Zell
> L180: Run `lumiere skill setup` to install the built-in `lumiere` agent skill into detected coding agents (Claude Code, 

## 星数曲线

```mermaid
xychart-beta
    title "aduverger/lumiere 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 44
    line [4, 6, 7, 8, 12, 24, 26, 31, 33, 37, 41]
```

2026-12-13 4 → 2026-12-25 41（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `58eadcf3869a` · [字段定义](../../DATASET.md)*
