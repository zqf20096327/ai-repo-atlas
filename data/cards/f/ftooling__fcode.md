# ftooling/fcode

⭐ 362 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**面向开发者的 Rust 原生编码 agent 运行框架（CLI/TUI/桌面）**

以单一 Rust 工作区编译的编码 agent 框架：一个守护进程持有 append-only SQLite 日志，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP 服务器基于同一日志保持同步。支持通过 /connect 目录接入 330 多个模型提供方并自动探测本地服务器（Ollama/LM Studio/llama.cpp/vLLM）；shell 命令经 Landlock/Seatbelt/AppContainer 沙箱执行；内置 /swarm 多 agent 协调与独立会话 worktree。当前未正式签名发布，以 SHA256SUMS.txt 校验。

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

- 单守护进程 + SQLite 事件日志驱动 CLI/TUI/桌面/ACP/MCP 多界面同步
- /connect 目录接入 330+ 提供方，自动探测本地 Ollama/LM Studio/llama.cpp/vLLM
- OS 原生沙箱：Linux Landlock、macOS Seatbelt、Windows AppContainer
- /swarm 多 agent 协调（orchestrator/planner/critic/git worktree 工作进程）

## 适用场景

- 在终端或桌面中以本地优先方式运行编码 agent
- 通过 MCP 与 ACP 把 agent 接入编辑器和其他工具链
- 需要沙箱隔离 shell 命令执行的开发工作流
- 用 /swarm 在多个 worktree 中并行运行 agent 任务

## 场景标签

`Agent 框架` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Native Rust coding-agent harness: CLI, Ratatui TUI, Tauri v2 Desktop, MCP, ACP, and multi-agent /swarm on one event
> L17: Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. `fcode` compile
> L22: - **Zero-config launch, 330 providers:** Pick up existing env keys or local servers automatically (`Ollama`, `LM St

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fcode 星数(近 11 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 158 --> 380
    line [176, 179, 189, 204, 348, 349, 353, 355, 358, 361, 362]
```

2026-12-19 176 → 2026-12-31 362（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6013eb965bfa` · [字段定义](../../DATASET.md)*
