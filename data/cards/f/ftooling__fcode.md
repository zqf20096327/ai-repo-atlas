# ftooling/fcode

⭐ 348 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**Rust 原生 coding-agent：CLI/TUI/桌面一体，多代理协同**

以原生 Rust 编译的编码代理框架：单一守护进程持有 append-only SQLite 日志，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP 服务器基于同一日志保持同步。自动探测 Ollama/LM Studio 等本地服务并连接 330 个 provider；内置 /swarm 多代理协调（orchestrator/planner/critic/git worktree worker）；文件写入使用 LINE#HASH 锚点与变更前检查点。提供 Linux/macOS/Windows 安装脚本及 brew/scoop/cargo 安装方式。AGPL-3.0-or-later 许可。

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

- 单一守护进程 + 事件溯源 SQLite 日志，多界面同步
- 自动探测本地 Ollama/LM Studio/llama.cpp/vLLM，可连 330 个 provider
- 内置 /swarm 多代理协调与 critic 否决机制
- 6 个零凭据内置 MCP 预设及远程 MCP 服务器接入

## 适用场景

- 在终端或桌面用自然语言驱动代理修改代码
- 本地模型环境下运行编码代理而不依赖 Node/Python
- 多代理并行任务与代码评审工作流

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Native Rust coding-agent harness: CLI, Ratatui TUI, Tauri v2 Desktop, MCP, ACP, and multi-agent /swarm on one event
> L21: - **Zero-config launch, 330 providers:** Pick up existing env keys or local servers automatically (`Ollama`, `LM St
> L22: - **Built-in `/swarm` coordination:** An orchestrator, planner, cross-family critic, and git worktree workers run a

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fcode 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 159 --> 365
    line [176, 179, 189, 204, 348]
```

2026-12-19 176 → 2026-12-23 348（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9290efaf80c3` · [字段定义](../../DATASET.md)*
