# ftooling/fcode

⭐ 176 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**面向开发者的原生 Rust 编码 Agent：CLI/TUI/桌面三形态**

以单一 Rust 工作区实现的编码 agent harness：一个 daemon 维护 append-only SQLite 事件日志，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP 服务器基于同一日志保持状态同步。内置 /swarm 多 agent 协调（orchestrator、planner、critic、git worktree worker），文件写入使用 LINE#HASH 锚点并在变更前自动建检查点。通过 /connect 目录接入 330+ 提供商并可自动探测本地服务器；发布脚本、brew/scoop/cargo 安装途径与 Windows 安装包。基准对比表与 opencode、Claude Code 等工具并列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 SQLite 事件日志驱动 CLI/TUI/桌面/ACP/MCP 多端同步
- 内置 /swarm 多 agent 协调：逻辑文件锁与 critic 否决机制
- 330+ 提供商 /connect 目录，自动探测 Ollama/LM Studio/llama.cpp/vLLM
- 6 个零凭据内置 MCP 预设与远程 Streamable HTTP/SSE 服务器支持

## 适用场景

- 在终端或桌面端让 AI agent 修改代码库并自动建检查点
- 用 git worktree worker 并行跑多 agent 任务
- 通过 MCP 协议把编码 agent 接入编辑器工作流
- 在本地用 Ollama/vLLM 等本地服务器驱动编码 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Native Rust coding-agent harness — CLI, Ratatui TUI, Tauri v2 Desktop, MCP, ACP, and multi-agent /swarm on one even
> L17: Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. `fcode` compile
> L21: - **Zero-config launch, 330+ providers:** Pick up existing env keys or local servers automatically (`Ollama`, `LM S


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `472b5c282d93` · [字段定义](../../DATASET.md)*
