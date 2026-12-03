# agent-of-empires/agent-of-empires

⭐ 5,284 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/agent-of-empires/agent-of-empires) · [官网](http://www.agent-of-empires.com/) · 组织维护

**多 AI 编码 agent 编排器：TUI/Web 管理多个 agent 会话**

本地运行的 AI 编码 agent 编排器：在同一台机器上以持久会话方式运行并协调多个 agent CLI，每个会话可绑定独立分支并可选放入容器沙箱；通过 TUI 或浏览器 Web 面板（支持手机访问）查看终端与 diff。依赖 tmux 与 POSIX 进程处理（Windows 仅经 WSL2），无需账号或托管服务，Docker 为可选项。提供 Homebrew、安装脚本、Nix 与源码构建方式，另含 CLI 与 HTTP API 文档。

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

- 每个 agent 运行在持久 tmux 会话中，可绑定独立分支与容器沙箱
- TUI 与 Web 面板双入口，手机浏览器可访问终端视图
- 关闭后会话继续在后台运行
- 支持 Claude Code、Codex CLI、Gemini CLI、Copilot CLI 等多种 agent CLI

## 适用场景

- 在手机上通过 Web 面板查看并操控本机的编码 agent
- 同时编排多个 agent 在不同分支上并行开发
- 外出时让 agent 持续构建，回来后审查 diff

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: **An AI coding agent orchestrator with the building blocks for your own
> L22: The factory is yours. It runs locally, drives the agent CLIs you already use,

## 星数曲线

```mermaid
xychart-beta
    title "agent-of-empires/agent-of-empires 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 3190 --> 5474
    line [3396, 3398, 3401, 3380, 3848, 4064, 4144, 4233, 4304, 4372, 4515, 4612, 4648, 4670, 4609, 4591, 4700, 4761, 4880, 4945, 5019, 5089, 5161, 5220, 5284]
```

2026-10-31 3,396 → 2026-12-03 5,284（+1,888）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `bb680d913bb5` · [字段定义](../../DATASET.md)*
