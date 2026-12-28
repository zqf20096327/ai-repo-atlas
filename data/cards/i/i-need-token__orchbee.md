# i-need-token/orchbee

⭐ 65 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/i-need-token/orchbee) · [官网](https://orchbee.com) · 个人维护 · 中文 README

**在单一空间编排多个 AI 编码 agent 的终端多路复用器**

基于 Ghostty 内核的终端多路复用器与桌面应用：让 Claude Code、Codex、Antigravity CLI 等 30 多个 agent CLI 在各自终端中按原样运行，并在后台持久化 Session，可从终端、桌面应用与命令行多端接入同一 Session。核心机制是复用与编排：识别各 agent 状态（如等待输入以黄色标记）、支持一个 agent 通过命令行启动另一个 agent 并读取其输出、按 Git worktree 隔离各任务分支。提供 Git 分支图、变更审阅、服务器端口管理与 SSH 远程机器接入。不替代已有 agent，沿用用户自己的账号与设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别 30+ 个 agent CLI 并汇总展示各自状态
- Session 后台持久化，可从终端/桌面/CLI 多端实时接入
- agent 可通过 orchbee CLI 启动并编排其他 agent
- Git worktree 隔离、分支图与变更逐文件审阅

## 适用场景

- 同时运行多个编码 agent 并在统一界面监督它们的状态
- 让一个 agent 分派子任务给多个子 agent 并随时介入
- 为不同任务开独立 worktree 分支，合并前逐文件审阅变更
- 通过 SSH 把多台机器上的 agent 汇总到同一列表

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Its core is multiplexing.** A conventional terminal session ends when its window closes. An Orchbee Session persi
> L23: **This makes Orchbee a shared environment for people and agents.** Every operation available to a person is equally
> L25: Orchbee recognizes more than 30 agent CLIs, presents the status of each at a glance, and organizes work by project 

## 星数曲线

```mermaid
xychart-beta
    title "i-need-token/orchbee 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 70
    line [14, 17, 19, 20, 21, 23, 27, 28, 29, 30, 37, 42, 44, 48, 49, 52, 55, 58, 61, 63, 64, 65, 65]
```

2026-11-29 14 → 2026-12-28 65（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `90423fead232` · [字段定义](../../DATASET.md)*
