# Sma1lboy/rove

⭐ 205 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Sma1lboy/rove) · [官网](https://rove.run) · 个人维护

**在终端统一管理多个编码 agent 的工作区**

Rove 是一个面向终端的 agentic 开发环境（ADE），将 Claude Code、Codex、Copilot 等多个编码 agent CLI 汇聚在同一窗口：每个任务运行在独立 git worktree 与分支上，断开后 agent 继续运行。核心机制包括用量耗尽时把任务切换到另一 agent 并在同分支续做、agent 间通过 `rove api` 直接交接任务、TUI/桌面应用/浏览器/手机访问同一会话、Kanban 任务板、定时与 CI 触发的 Routines，以及通过 Mods 扩展面板与引擎。运行依赖 git 与至少一个 agent CLI，支持 macOS/Linux/Windows（Bun ≥ 1.3.11）。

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

- 每个任务独立 git worktree 与分支，多任务并行互不覆盖
- 一个 agent 用量耗尽可切换到另一引擎并在同分支继续
- TUI、桌面应用、浏览器、手机访问同一套会话
- Mods 系统以 rove-mod.toml 清单扩展面板、命令与引擎

## 适用场景

- 同时运行多个编码 agent 处理重构、修 bug、评审等不同任务
- Claude Code 配额用尽时把任务无缝交给 Codex 继续
- 通过 SSH 在远程机器或沙箱中运行 agent 并随时重连查看
- 定时提示或 CI 失败时自动触发无人值守任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Rove: one workspace for every coding agent. One agent splits a job and hands the parts to Claude Code, Codex, Antig
> L5: Rove is an agentic development environment (ADE) for your terminal. Claude Code, Codex, Copilot and a dozen more wor
> L43: - **The real CLIs.** Each task picks its engine; Rove runs that CLI with its own auth, permissions and models (Engi

## 星数曲线

```mermaid
xychart-beta
    title "Sma1lboy/rove 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 189 --> 206
    line [190, 192, 193, 194, 195, 196, 198, 199, 200, 201, 200, 203, 202, 203, 204, 203, 204, 203, 205]
```

2026-12-03 190 → 2027-01-01 205（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `94ea3ff10e34` · [字段定义](../../DATASET.md)*
