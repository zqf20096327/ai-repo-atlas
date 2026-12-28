# rednafi/rexdiff

⭐ 108 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/rednafi/rexdiff) · 个人维护

**在 Rex 旁审查编码 agent 代码改动的 diff 工具**

rexdiff 是一款面向编码 agent 工作流的代码审查工具：在 Rex 的相邻窗格中打开 diff 视图，支持仅显示 agent 最近一轮的改动范围（last-turn scope），用户按 s 键可将带文件与行号的评论粘贴进 agent 输入框，由 agent 修正。通过 Homebrew cask 安装，配合 Shift + Cmd + R 快捷键在 agent 旁边启动。MIT 许可，提供用户指南、架构文档与测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- diff 在 Rex 相邻窗格打开，无需切换应用
- last-turn 范围只显示 agent 最近一轮的改动
- 按 s 键把评论（含文件与行号）粘贴进 agent 输入框
- 提供 Homebrew cask 安装方式

## 适用场景

- 审查编码 agent 修改的文件差异
- 针对 agent 改动按行写评论并回传给 agent 修正
- 在单一窗口内完成 agent 交互与代码审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  Review what your coding agent changed, without leaving Rex.
> L20:  An agent edits a Go file. rexdiff opens beside it, two comments go to the agent, and the agent fixes both.
> L26: - Press `s` and rexdiff pastes your comments into the agent's input, each with its file

## 星数曲线

```mermaid
xychart-beta
    title "rednafi/rexdiff 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 52 --> 113
    line [58, 57, 58, 59, 66, 72, 74, 75, 76, 77, 79, 81, 83, 84, 85, 93, 95, 100, 107, 108, 108]
```

2026-11-29 58 → 2026-12-28 108（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9bdcaf766295` · [字段定义](../../DATASET.md)*
