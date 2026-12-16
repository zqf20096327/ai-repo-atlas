# yicheng47/runner

⭐ 621 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**为开发者编排多个终端编程 agent 协同执行同一任务**

Runner 是一个桌面应用，把多个 CLI 编码 agent（Claude Code、Codex、Antigravity CLI、pi 等）组织进可复用的 crew，在同一任务（mission）中协作：每个 agent 保留自己的 TUI 运行在真实 PTY 终端中，同时共享一条 mission feed 互相交接并向用户提问。提供 `runner` CLI、后台服务 runnerd（关闭应用后 session 保留）、MCP/技能统一管理、文件侧栏、iOS 远程查看（中继服务处于私测，目前仅限中国大陆）。以 MIT 许可发布，基于 GPUI 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可复用 crew 配置，支持 .crew.toml / .role.toml 离线导入导出
- 每个 agent 运行在真实 PTY 终端，基于 libghostty-vt 渲染
- runnerd 后台服务使 agent 会话在应用关闭后继续存在
- runner CLI 可在应用关闭时启动聊天、发射 crew、跟踪 mission

## 适用场景

- 让 coder 与 reviewer 两个 agent 组成 crew 完成编码与代码审查
- 在一台桌面应用里同时管理多个 CLI 编码 agent 的会话
- 通过 iPhone 远程查看和响应配对电脑上的 agent 任务

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Claude Code, Codex, Antigravity CLI and pi on the same task, in one mission. Each agent keeps its own TUI in a rea
> L43: Runner brings CLI coding agents together in reusable crews, with real terminals and a shared mission feed. Your ses
> L74: - **The `runner` CLI** — Your agents, scripts and terminal can start chats, launch crews and follow missions with t

## 星数曲线

```mermaid
xychart-beta
    title "yicheng47/runner 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 510 --> 642
    line [521, 527, 537, 541, 543, 546, 548, 551, 561, 574, 580, 583, 586, 591, 592, 596, 600, 601, 600, 602, 616, 620, 622, 626, 631, 621]
```

2026-11-17 521 → 2026-12-16 621（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5b3889e25656` · [字段定义](../../DATASET.md)*
