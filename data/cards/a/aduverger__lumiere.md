# aduverger/lumiere

⭐ 26 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/aduverger/lumiere) · [官网](https://lumiere.computer) · 个人维护

**终端并排 diff 查看器，可在 diff 中与编码 agent 双向评论**

Rust 编写的终端 diff 查看器（TUI），支持 Git 与 Jujutsu，可打开工作区改动、分支、提交区间或 GitHub PR（经 gh CLI），默认仅显示 hunk 并可一键展开全文。关键机制：在 diff 内选中行发起评论线程，工具将文件、行号与上下文发送给已连接的编码 agent，agent 通过 `lumiere thread reply` 回复并实时显示在查看器中；支持多仓库工作区批量发送评论、线程按分支/PR 持久化。无 agent 时可仅排队评论并输出到 stdout。需 Rust 1.97.1+ 构建。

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

- 在 diff 内与编码 agent 建立双向评论线程，Markdown 回复实时显示
- 多仓库工作区查看与跨仓库批量发送评论
- 原生 Git 与 Jujutsu 支持，GitHub PR 查看与堆叠提交逐步评审
- 自动发现终端/多路复用器（tmux、Zellij、Kitty 等）并附着其中的 agent

## 适用场景

- 在终端里对照 diff 向编码 agent 提出修改意见并读取回复
- 评审 GitHub PR 或逐个提交检查一段改动
- 在包含多个仓库的工作区中统一提交评审评论

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Lumiere is a fast, side-by-side terminal diff viewer for reviewing code with your coding agent. Comment on any line
> L165: - **Agent discovery:** Lumiere detects your terminal or multiplexer (Rex, Herdr Core (`hc`), Herdr TUI, tmux, Zell

## 星数曲线

```mermaid
xychart-beta
    title "aduverger/lumiere 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 28
    line [4, 6, 7, 8, 12, 24, 26]
```

2026-12-13 4 → 2026-12-21 26（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1653ae2b9e6d` · [字段定义](../../DATASET.md)*
