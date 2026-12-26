# ftooling/fcode

⭐ 355 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**给开发者的本地优先 Rust 编码 agent 工具：CLI/TUI/桌面三形态**

fcode 是以原生 Rust 编写的编码 agent 工具集，单一 daemon 持有 append-only SQLite 日志，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP 服务器共享同一状态。内置 /swarm 多 agent 协调（编排器、规划器、critic 否决、git worktree worker），文件写入使用 LINE#HASH 锚点并自动创建检查点，shell 命令经 Landlock/Seatbelt/AppContainer 沙箱执行。支持 330 个 provider 的 /connect 目录与本地服务器自动探测。提供脚本安装、包管理器、桌面安装包与源码编译四种途径。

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

- CLI、Ratatui TUI、Tauri v2 桌面应用共享单一事件溯源 daemon
- 内置 /swarm 多 agent 协调：编排器、规划器、critic 否决、git worktree worker
- 330 个 provider 的 /connect 目录，自动探测 Ollama/LM Studio/llama.cpp/vLLM 本地服务
- OS 原生 shell 沙箱（Landlock/Seatbelt/AppContainer）与 LINE#HASH 编辑锚点

## 适用场景

- 在终端或桌面中运行编码 agent 修改本地仓库
- 用多 agent swarm 并行处理带文件锁的代码任务
- 通过 MCP/ACP 将编码 agent 接入编辑器与其他工具

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Native Rust coding-agent harness: CLI, Ratatui TUI, Tauri v2 Desktop, MCP, ACP, and multi-agent /swarm on one event
> L17: Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. `fcode` compile
> L23: - **Built-in `/swarm` coordination:** An orchestrator, planner, cross-family critic, and git worktree workers run a

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fcode 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 159 --> 372
    line [176, 179, 189, 204, 348, 349, 353, 355]
```

2026-12-19 176 → 2026-12-26 355（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `90a943e19782` · [字段定义](../../DATASET.md)*
