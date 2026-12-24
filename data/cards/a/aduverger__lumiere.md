# aduverger/lumiere

⭐ 37 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aduverger/lumiere) · [官网](https://lumiere.computer) · 个人维护

**面向编程 agent 的终端并排 diff 审阅工具**

用 Rust 编写的终端 diff 查看器，支持并排/统一布局、语法高亮、hunk 聚焦与全文件切换，可审阅工作区改动、提交区间、GitHub PR 及多仓库工作区。关键机制是在 diff 内嵌双向审阅线程：选中代码行后发送文件与上下文给已连接的编程 agent，agent 通过 `lumiere thread reply` 回复并实时显示在查看器中；支持自动发现 tmux/Zellij/Kitty 等终端或复用器中的 agent，线程按分支/PR 持久化。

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

- diff 内双向线程：选中行评论后与编程 agent 往返讨论，Markdown 回复实时显示
- 自动发现终端/复用器（tmux、Zellij、Kitty、iTerm2 等）中的运行 agent 并附加
- 多仓库工作区审阅，可跨仓库合并发送排队评论
- 原生支持 Git 与 Jujutsu，支持 GitHub PR 与堆叠提交逐步审阅

## 适用场景

- 在终端里对着改动逐行向编程 agent 提问并跟进修改
- 审阅 GitHub PR 或分支提交区间时保持 hunk 聚焦
- 在一个父目录下同时审阅多个仓库的改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Lumiere is a fast, side-by-side terminal diff viewer for reviewing code with your coding agent. Comment on any line
> L166: - **Agent discovery:** Lumiere detects your terminal or multiplexer (Rex, Herdr Core (`hc`), Herdr TUI, tmux, Zell

## 星数曲线

```mermaid
xychart-beta
    title "aduverger/lumiere 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1 --> 40
    line [4, 6, 7, 8, 12, 24, 26, 31, 33, 37]
```

2026-12-13 4 → 2026-12-24 37（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `23be34e480f5` · [字段定义](../../DATASET.md)*
