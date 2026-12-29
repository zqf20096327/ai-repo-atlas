# ftooling/fcode

⭐ 358 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**为开发者提供原生 Rust 编码代理 harness（CLI/TUI/桌面/MCP）**

fcode 是一个编译为原生 Rust 的 coding-agent harness：单一 daemon 持有 append-only SQLite journal，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP 服务器共享同一事件源状态。支持 OS 级 shell 沙箱（Linux Landlock、macOS Seatbelt、Windows AppContainer）、LINE#HASH 锚点的文件写入与自动 checkpoint、/swarm 多代理协调（orchestrator/planner/critic/worktree workers），以及 330 个 provider 接入，包括自动探测本地服务器（Ollama、LM Studio、llama.cpp、vLLM）和 /connect 目录。限制：AGPL-3.0-or-later 许可，需要 Rust 1.90+ 才能从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 daemon + 事件源 SQLite journal，多界面（CLI/TUI/Desktop/ACP/MCP）状态同步
- OS 原生 shell 沙箱：Landlock/Seatbelt/AppContainer，缺失沙箱助手时 fail closed
- 330 provider 支持，自动探测本地服务器并经 /connect 目录接入云服务
- /swarm 多代理协调：git worktree workers、文件锁与 critic veto

## 适用场景

- 在终端或桌面中以本地沙箱运行编码代理会话
- 通过 MCP 服务器/客户端接入编辑器与工具链
- 用 /swarm 在多个 worktree 中并行编排代理任务
- 以 BYOK 方式连接本地或云端模型服务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Native Rust coding-agent harness: CLI, Ratatui TUI, Tauri v2 Desktop, MCP, ACP, and multi-agent /swarm on one event
> L17: Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. `fcode` compile

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fcode 星数(近 10 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 158 --> 376
    line [176, 179, 189, 204, 348, 349, 353, 355, 358, 358]
```

2026-12-19 176 → 2026-12-29 358（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `61f77df53149` · [字段定义](../../DATASET.md)*
