# aduverger/lumiere

⭐ 31 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/aduverger/lumiere) · [官网](https://lumiere.computer) · 个人维护

**终端内并排 diff 查看器：在 diff 中直接与编码 agent 双向对话**

Rust 编写的终端 TUI 工具，用于在 diff 视图中审查代码并与正在运行的编码 agent 交互：选中行或 hunk 后按 i 发起评论，工具将文件、行号与代码上下文发送给 agent，agent 通过 `lumiere thread reply` 的 Markdown 回复实时显示在同一线程中。支持工作区变更、提交区间、GitHub PR（依赖 gh CLI）、多仓库工作区、Git 与 Jujutsu 后端，提供安装脚本、Homebrew、Cargo 等安装方式，需 Rust 1.97.1+。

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

- diff 内锚定行/hunk/文件的双向评论线程，带 resolve/reopen 与队列批量发送
- 自动检测终端/多路复用器并附加到 pi、Claude Code、Codex、Antigravity 等编码 agent
- 多仓库工作区审查，一次消息向所有仓库发送排队评论
- 原生 Git 与 Jujutsu 支持，提供 GitHub PR 与堆叠提交逐段审查

## 适用场景

- 在终端里对照 diff 给编码 agent 留评审意见并即时读回复
- 审查 GitHub PR 或分支累计改动
- 在含多个仓库的工作区集中提交评审反馈
- 不接 agent 时把排队评论导出到 stdout

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Lumiere is a fast, side-by-side terminal diff viewer for reviewing code with your coding agent. Comment on any line
> L165: - **Agent discovery:** Lumiere detects your terminal or multiplexer (Rex, Herdr Core (`hc`), Herdr TUI, tmux, Zell

## 星数曲线

```mermaid
xychart-beta
    title "aduverger/lumiere 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 33
    line [4, 6, 7, 8, 12, 24, 26, 31]
```

2026-12-13 4 → 2026-12-22 31（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3be5c6670fb0` · [字段定义](../../DATASET.md)*
