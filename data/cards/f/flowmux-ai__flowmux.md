# flowmux-ai/flowmux

⭐ 23 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/flowmux-ai/flowmux) · [官网](https://flowmux.org) · 组织维护

**面向 AI 编码 agent 的多路复用终端，集成通知与可控浏览器**

基于 Electron 的桌面终端应用，运行于 Linux、macOS 和 Windows，将多个 AI 编码 agent 的终端、聊天标签页、浏览器标签页与任务通知放在一个窗口内管理。提供分屏与总览模式、Git worktree 面板、代码评审反馈发送、会话分叉树（Session Flow）、SSH 远程工作区、Team workspace（主 agent 委派 worker agent）与像素画风格的 AgentOffice 状态视图。提供安装脚本、安装包与源码构建途径，安装时可选配置 claude、codex、agy 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code、Codex、OpenCode、Gemini CLI、Cline、Antigravity 等 agent 的通知、聊天与会话分叉
- 内置浏览器标签页，agent 可通过 flowmux browser CLI 读取页面、填表、点击
- Team workspace 支持一个主 agent 委派多个 worker agent 在分屏中并行工作
- SSH 工作区、Git worktree 面板与跨工作区终端输出搜索

## 适用场景

- 在同一窗口并行运行多个 AI 编码 agent 并追踪哪个需要审批
- 让 agent 操作内置浏览器完成网页读取与表单填写
- 通过分叉会话尝试多种修复方案并对比结果
- 用主 agent 委派研究、实现与评审任务给多个 worker agent

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4: **Agent Workflow Multiplexer Terminal** — *Go with the agents' flow.*
> L16: Run AI coding agents side by side, with terminals, browser tabs, and task
> L79: Know which agent needs you. When Claude Code, Codex, OpenCode, Gemini CLI,

## 星数曲线

```mermaid
xychart-beta
    title "flowmux-ai/flowmux 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-01 23 → 2026-12-31 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1aab8e2c4dcf` · [字段定义](../../DATASET.md)*
