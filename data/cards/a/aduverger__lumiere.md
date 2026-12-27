# aduverger/lumiere

⭐ 47 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/aduverger/lumiere) · [官网](https://lumiere.computer) · 个人维护

**终端内并排 diff 查看器：在 diff 中与编码 agent 双向评论**

Rust 编写的终端 TUI diff 查看器，支持工作区变更、分支、提交区间、GitHub PR（--pr）与多仓库工作区，默认仅展示 hunk 并可展开全文件。核心机制是在 diff 内对任意行发起评论线程，将文件、行号与上下文发送给正在运行的编码 agent（pi、Claude Code、Codex 等），agent 回复以 Markdown 实时显示在同一线程中；评论可排队批量发送、resolve/reopen 并按分支/PR 持久化。原生支持 Git 与 Jujutsu，可经安装脚本、Homebrew、Cargo 等安装（Rust 1.97.1+），macOS 与 Linux 可用。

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

- diff 内嵌双向 agent 评论线程，评论随代码移动或标记 outdated
- 自动检测终端/多路复用器（tmux、Zellij、Kitty 等）并附着运行中的编码 agent
- 多仓库工作区：跨仓库切换并可一条消息发送全部排队评论
- GitHub PR 审查（--pr/--detect-pr）与 --stacked 逐提交审阅

## 适用场景

- 在终端里像 GitHub PR 那样逐 hunk 审查本地改动
- 针对 diff 中的代码行直接与编码 agent 迭代讨论
- 一次审查包含 api/、web/ 等多个仓库的工作区变更

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Lumiere is a fast, side-by-side terminal diff viewer for reviewing code with your coding agent. Comment on any line
> L172: - **Agent discovery:** Lumiere detects your terminal or multiplexer (Rex, Herdr Core (`hc`), Herdr TUI, tmux, Zell

## 星数曲线

```mermaid
xychart-beta
    title "aduverger/lumiere 星数(近 13 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 51
    line [4, 6, 7, 8, 12, 24, 26, 31, 33, 37, 41, 44, 47]
```

2026-12-13 4 → 2026-12-27 47（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `880acd05bab5` · [字段定义](../../DATASET.md)*
