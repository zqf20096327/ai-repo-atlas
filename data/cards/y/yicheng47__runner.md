# yicheng47/runner

⭐ 651 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**让多个终端编码 Agent 协作完成同一任务的桌面终端复用器**

基于 Rust、GPUI 与 libghostty-vt 构建的原生桌面终端复用器，让 Claude Code、Codex、Copilot CLI 等编码 Agent CLI 在同一任务下协作，各自保留独立终端界面。核心机制：可复用 crew（角色+提示词+模型组合）、mission 任务分发与交接、共享消息流中向用户提问、runnerd 后台服务保持会话、runner CLI 支持 --json 结构化调用、iOS 端到端加密远程接入。Agent 分为一线/社区/基线三档支持级别，会话历史保留在本机。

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

- crew 机制：保存角色提示词、Agent 与模型组合，共享指令协作
- mission 任务分发，Agent 间交接工作并在共享消息流提问
- runner CLI 可在桌面应用关闭时启动聊天与 crew，输出 JSON
- runnerd 后台服务保持会话，支持 iPhone 端到端加密远程连接

## 适用场景

- 组织 coder/reviewer 配对编程 crew 互相检查 diff
- 同时运行多个编码 Agent 并在同一界面审阅各自改动
- 通过 iPhone 远程查看和接管桌面上的 Agent 会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Runner is a modern terminal multiplexer for coding agents.
> L83: - **Runner CLI.** Agents and scripts can use `runner` to start chats, launch crews and follow missions, even with t
> L90: |First-tier|Claude Code, Codex, Antigravity CLI, pi|The Runner team tests these integrations and tracks upstream CL

## 星数曲线

```mermaid
xychart-beta
    title "yicheng47/runner 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 538 --> 661
    line [548, 551, 561, 574, 580, 583, 586, 591, 592, 596, 600, 601, 600, 602, 616, 620, 622, 626, 631, 621, 623, 629, 638, 641, 644, 648, 651]
```

2026-11-24 548 → 2026-12-23 651（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8e4d9f5b69fe` · [字段定义](../../DATASET.md)*
