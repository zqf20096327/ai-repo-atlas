# ftooling/fcode

⭐ 189 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**原生 Rust 编码 Agent 工具：CLI/TUI/桌面三形态 + 多智能体**

以单个原生 Rust workspace 实现的编码 agent：一个守护进程持有 append-only SQLite 日志，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP 服务器基于同一日志保持同步。支持自动探测本地服务与环境变量密钥、可搜索的 /connect 目录接入 330 个 provider、内置 /swarm 多智能体编排（orchestrator/planner/critic/worktree worker 与逻辑文件锁）、6 个零凭据内置 MCP 预设及远程 MCP 服务器。面向需要在终端或桌面中使用 AI 编码代理的开发者。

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

- 单一原生 Rust 进程，无 Python/Node/Electron，启动约 0.96 ms、峰值 RSS 4.2 MiB
- 自动探测 Ollama/LM Studio/llama.cpp/vLLM 本地服务，/connect 目录覆盖 330 个 provider
- 内置 /swarm 多智能体编排：orchestrator、planner、cross-family critic 与 git worktree worker
- 文件写入使用 LINE#HASH 锚点，变更前自动 checkpoint；6 个零凭据内置 MCP 预设

## 适用场景

- 在终端以 TUI 或单次 headless 模式运行 AI 编码代理
- 用桌面客户端同时管理多个编辑器/CLI 会话并保持历史同步
- 通过 /swarm 在多个 git worktree 上并行执行多智能体任务
- 接入本地推理服务或云端 provider 驱动编码工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Native Rust coding-agent harness — CLI, Ratatui TUI, Tauri v2 Desktop, MCP, ACP, and multi-agent /swarm on one even
> L17: Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. `fcode` compile
> L21: - **Zero-config launch, 330 providers:** Pick up existing env keys or local servers automatically (`Ollama`, `LM St

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fcode 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 175 --> 190
    line [176, 179, 189]
```

2026-12-19 176 → 2026-12-21 189（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9396bda1b6c5` · [字段定义](../../DATASET.md)*
