# yicheng47/runner

⭐ 600 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**给开发者的多终端编码 Agent 协调桌面端**

一款 macOS/Windows/Linux 桌面应用，把 Claude Code、Codex、Antigravity CLI、pi 等命令行编码 Agent 编组为可复用 crew，在同一任务（mission）中协作：每个 Agent 保留独立真实 PTY 终端，共享任务信息流，支持会话分槽停止/恢复、`.crew.toml` 模板导入导出、`runner` CLI 启动、后台 `runnerd` 服务在应用关闭后维持会话。iOS App 可远程查看终端并回复提问，但中转服务器处于私测且目前仅限中国大陆。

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

- 可复用 crew：按角色编组多个 Agent，支持 .crew.toml/.role.toml 导入导出
- 每个 Agent 在真实 PTY 终端保持独立 TUI，含 IME/拼音输入与鼠标上报
- runner CLI 与 runnerd 后台服务：应用关闭后 Agent 会话仍存活
- Settings 内集中管理各 Agent 的 MCP 服务器与 skills 配置

## 适用场景

- 让 coder 与 reviewer 两个 Agent 组队完成编码与审查流程
- 在一台机器上同时管理 Claude Code/Codex 等多个编码 Agent 会话
- 通过手机远程查看终端并回答 Agent 提出的问题

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Claude Code, Codex, Antigravity CLI and pi on the same task, in one mission. Each agent keeps its own TUI in a rea
> L43: Runner brings CLI coding agents together in reusable crews, with real terminals and a shared mission feed. Your ses
> L74: - **The `runner` CLI** — Your agents, scripts and terminal can start chats, launch crews and follow missions with t

## 星数曲线

```mermaid
xychart-beta
    title "yicheng47/runner 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 351 --> 622
    line [437, 373, 490, 504, 510, 514, 515, 518, 519, 521, 527, 537, 541, 543, 546, 548, 551, 561, 574, 580, 583, 586, 591, 592, 596, 600]
```

2026-11-02 437 → 2026-12-05 600（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `aa5c7c87519a` · [字段定义](../../DATASET.md)*
