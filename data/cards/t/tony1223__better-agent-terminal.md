# tony1223/better-agent-terminal

⭐ 525 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tony1223/better-agent-terminal) · 个人维护 · 中文 README

**开发者的多工作区终端聚合器，内置 Claude Code/Codex 面板**

基于 Tauri 的桌面终端聚合应用：多工作区组织多个项目终端（xterm.js），内置 Claude Code（SDK 方式）与 Codex 两种 agent 面板，支持权限模式、会话恢复/分叉、subagent 跟踪、状态栏（token/费用/限流用量）与缓存成本提示。另提供文件浏览、Git 提交/diff 查看、GitHub PR/issue 面板、代码片段管理（SQLite）与 Procfile 进程面板。v3.0 起为 Tauri-only（移除 Electron），支持 iOS/Android 客户端（需 v3.1.3+）及英/繁中/简中界面。面向需要在一处管理多项目终端与编码 agent 的开发者。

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

- 内置 Claude Code agent 面板：权限模式、会话恢复/分叉、subagent 跟踪
- Codex 备用后端：沙箱模式、审批策略、git worktree 隔离运行
- 状态栏 15 项指标：token、费用、5h/7d API 限流与缓存 TTL 提醒
- 多工作区终端、文件浏览、Git/GitHub 面板与片段管理

## 适用场景

- 在一个窗口管理多个项目的终端与 agent 会话
- 在隔离的 git worktree 中运行编码 agent 以保护主工作树
- 监控 Claude 会话的费用、限流与上下文用量
- 远程/移动端访问开发机的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **A Tauri-powered terminal aggregator with multi-workspace support and built-in AI agent integration**
> L12: Manage multiple project terminals in one window, with built-in Claude Code and Codex agent panels, file browser, gi
> L72: - **Built-in Claude Code** via SDK — Runs the agent directly inside the app; no separate terminal needed

## 星数曲线

```mermaid
xychart-beta
    title "tony1223/better-agent-terminal 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 522 --> 526
    line [523, 524, 525, 525]
```

2026-12-03 523 → 2027-01-02 525（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `bf25bdad9f86` · [字段定义](../../DATASET.md)*
