# agent-of-empires/agent-of-empires

⭐ 5,327 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/agent-of-empires/agent-of-empires) · [官网](http://www.agent-of-empires.com/) · 组织维护

**多 AI coding agent 编排器：TUI/Web 管理会话**

AoE 是一个 AI coding agent 编排工具，在本机持久会话中运行和协调多个 agent CLI，可各自独立分支并置于容器沙箱；通过终端 TUI 或浏览器 Web UI 操作，支持移动端访问。本地运行、不依赖托管服务或账号。安装需 tmux（Linux/macOS，Windows 仅限 WSL2），Docker 为可选沙箱组件；提供安装脚本、Homebrew、Nix、源码构建及 nightly 渠道，附 CLI 与 HTTP API 参考。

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

- 以持久 tmux 会话运行多个 agent CLI，关闭后后台继续运行
- TUI 与 Web 双界面，浏览器/手机端可访问终端与 diff
- 支持 worktree 独立分支与 Docker 容器沙箱
- 提供 CLI 与 HTTP API，本地运行无托管服务

## 适用场景

- 在手机浏览器上查看和操控本机运行的 coding agent
- 多个 agent 各自分支并行推进任务
- 离开电脑后让 agent 会话在后台持续工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **An AI coding agent orchestrator with the building blocks for your own
> L22: The factory is yours. It runs locally, drives the agent CLIs you already use,
> L41: Then run `aoe` for the terminal UI, or `aoe serve` for the web UI. Nix, source

## 星数曲线

```mermaid
xychart-beta
    title "agent-of-empires/agent-of-empires 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3704 --> 5432
    line [3848, 4064, 4144, 4233, 4304, 4372, 4515, 4612, 4648, 4670, 4609, 4591, 4700, 4761, 4880, 4945, 5019, 5089, 5161, 5220, 5284, 5288, 5284, 5281, 5281]
```

2026-11-08 3,848 → 2026-12-08 5,281（+1,433）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cb64fe1237a3` · [字段定义](../../DATASET.md)*
