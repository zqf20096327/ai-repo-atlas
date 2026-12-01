# yicheng47/runner

⭐ 586 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**在真实终端中协作运行多个 CLI 编码 agent 的桌面工具**

桌面应用（macOS Apple Silicon/Intel、Windows x64，Linux beta），把多个 CLI 编码 agent 组成可复用的 crew，在同一任务（mission）中协作：每个 agent 保留自己的 PTY 终端与 TUI，共享任务 feed，可 @ 交接、单独停启某个 slot。提供 runner CLI（支持 --json）、后台服务 runnerd 保持会话、iOS 配对远程控制（中继私有测试）、MCP/技能统一管理、桌面通知与项目目录绑定。本地存储会话与历史。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一等支持的四个 agent 运行时：Claude Code、Codex、Antigravity CLI、pi
- crew 以 .crew.toml/.role.toml 离线导入导出，examples/ 提供多套模板
- runnerd 后台服务使 agent 会话在应用关闭后继续存在
- runner CLI 支持启动 chat/crew 并跟踪 mission，含 --json 输出

## 适用场景

- 让一个 agent 写代码、另一个 agent 审查 diff 的结对流程
- 在桌面与 iPhone 之间跟随并响应正在运行的编码任务
- 统一管理各 agent 的 MCP 服务器与技能开关

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Claude Code, Codex, Antigravity CLI and pi on the same task, in one mission. Each agent keeps its own TUI in a rea
> L43: Runner brings CLI coding agents together in reusable crews, with real terminals and a shared mission feed. Your ses
> L74: - **The `runner` CLI** — Your agents, scripts and terminal can start chats, launch crews and follow missions with t

## 星数曲线

```mermaid
xychart-beta
    title "yicheng47/runner 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 352 --> 607
    line [414, 418, 420, 423, 437, 373, 490, 504, 510, 514, 515, 518, 519, 521, 527, 537, 541, 543, 546, 548, 551, 561, 574, 580, 583, 586, 586]
```

2026-10-29 414 → 2026-12-01 586（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3e1518d31198` · [字段定义](../../DATASET.md)*
