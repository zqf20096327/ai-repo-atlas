# flowmux-ai/flowmux

⭐ 23 · Rust · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/flowmux-ai/flowmux) · [官网](https://flowmux.org) · 组织维护

**在 Linux/macOS 终端中并行运行与通知管理 AI 编码 agent**

面向 Linux 与 macOS 的终端多路复用器，将 AI 编码 agent（Claude Code、Codex、OpenCode、Gemini CLI、Antigravity CLI）与终端标签、浏览器标签、任务通知集中在同一窗口。提供 agent 完成时的工作区高亮与桌面通知、agent 可通过 CLI 控制的浏览器标签、分屏与总览模式、Git worktree 面板、代码评审反馈回传 agent、会话 fork 树、SSH 工作区，以及由 lead agent 向分屏 worker 委派任务的 Team workspace。Ubuntu 24.04+/amd64 与 Apple Silicon macOS 提供安装脚本，支持源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行运行多个 AI 编码 agent，带工作区高亮与桌面通知
- agent 可通过 flowmux CLI 打开、读取、填写并点击浏览器页面
- 会话 fork 与 Session Flow 分支图，可在保留历史的情况下尝试多种修复
- Team workspace：lead agent 在分屏中委派 worker 并行工作

## 适用场景

- 同时跑多个编码 agent 并第一时间知道哪个需要审批
- 让 agent 操作浏览器页面同时自己旁观过程
- 把代码评审意见连同上下文直接发给运行中的 agent
- 通过 SSH 在远程主机上使用相同的标签与分屏工作流

## 场景标签

`编码 Agent` `代码审查` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: Run AI coding agents side by side, with terminals, browser tabs, and task
> L37: Know which agent needs you. When Claude Code, Codex, OpenCode, Gemini CLI,

## 星数曲线

```mermaid
xychart-beta
    title "flowmux-ai/flowmux 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-22 23 → 2026-12-21 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d54723010e21` · [字段定义](../../DATASET.md)*
