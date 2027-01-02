# ftooling/fcode

⭐ 370 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**本地优先的 Rust 编码 agent：终端/TUI/桌面三形态**

用 Rust 编写的开源编码 agent，提供 CLI、Ratatui TUI 与 Tauri v2 桌面应用三种形态，会话默认存储在本机。命令通过操作系统沙箱执行（Linux Landlock、macOS Seatbelt、Windows AppContainer），编辑基于 LINE#HASH 锚点防冲突并支持 /undo 回退；支持 MCP 客户端/服务器、ACP 协议扩展，/swarm 可将任务拆分给多个 agent，并在独立 worktree 中试运行。通过 npm、Homebrew、Scoop、安装脚本或源码安装，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/TUI/桌面共享同一 daemon 与 SQLite 会话记录
- Landlock/Seatbelt/AppContainer 三平台命令沙箱
- LINE#HASH 编辑锚点、/undo 回退与 worktree 试运行
- MCP/ACP 协议与 Skills、插件扩展机制

## 适用场景

- 在终端或桌面中用编码 agent 修改代码并逐条审阅 diff
- 本地模型（Ollama/llama.cpp 等）离线运行编码助手
- 用 /swarm 将开发任务拆给多个 agent 协作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: fcode is an open source, local-first coding agent written in Rust. Use it in the terminal, as a desktop app, or fro
> L82: - **Any model you like.** Local ones through Ollama, LM Studio, llama.cpp or vLLM, or your own key for a provider f
> L83: - **More than one agent.** `/swarm` makes a plan, lets a critic question it, then splits the work between several a

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fcode 星数(近 13 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 157 --> 389
    line [176, 179, 189, 204, 348, 349, 353, 355, 358, 361, 362, 370, 370]
```

2026-12-19 176 → 2027-01-02 370（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0afb330b9c86` · [字段定义](../../DATASET.md)*
