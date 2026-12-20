# aduverger/lumiere

⭐ 24 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/aduverger/lumiere) · [官网](https://lumiere.computer) · 个人维护

**面向 coding agent 的终端并排 diff 审查器：在 diff 内与 agent 双向讨论**

Rust 编写的终端 diff 查看器，支持 Git 与 Jujutsu，用于配合 coding agent 做代码审查：用户在并排视图中对任意行、hunk 或文件发起评论，工具将文件、行号与代码上下文发送给正在运行的 agent（如 pi、Claude Code、Codex、Antigravity），agent 通过 `lumiere thread reply` 回复并实时显示在同一线程中。支持工作区变更、提交区间、GitHub PR（依赖 gh CLI）、多仓库工作区、watch 模式与评论批量队列。安装途径包括安装脚本、Homebrew、Cargo；无 agent 时评论打印到 stdout。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 diff 中对选中行发起线程并与 coding agent 双向交流，回复实时内嵌显示
- 自动发现终端/多路复用器（tmux、Zellij、Kitty、iTerm2 等）并附着运行中的 agent
- 支持多仓库工作区、GitHub PR 审查与堆叠提交逐个步进
- 线程按分支/PR 持久化，代码变更时跟随移动行或标记 outdated

## 适用场景

- 在终端里对照 diff 与 coding agent 讨论修改意见
- 审查 GitHub PR 并标记已读文件
- 在一个工作区文件夹中跨多个仓库批量发送评论

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Lumiere is a fast, side-by-side terminal diff viewer for reviewing code with your coding agent. Comment on any line
> L165: - **Agent discovery:** Lumiere detects your terminal or multiplexer (Rex, Herdr Core (`hc`), Herdr TUI, tmux, Zell

## 星数曲线

```mermaid
xychart-beta
    title "aduverger/lumiere 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 26
    line [4, 6, 7, 8, 12, 24]
```

2026-12-13 4 → 2026-12-20 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `ff02a2bb2e5e` · [字段定义](../../DATASET.md)*
