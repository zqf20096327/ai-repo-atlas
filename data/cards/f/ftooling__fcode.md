# ftooling/fcode

⭐ 353 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**本地优先的 Rust 编码代理 harness：CLI/TUI/桌面统一引擎**

以单一 Rust 工作区编译的原生 coding-agent harness：一个常驻 daemon 持有 append-only SQLite 日志，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP 服务器基于同一日志保持同步。核心机制包括 LINE#HASH 锚点编辑与自动检查点、内置 /swarm 多代理协调（编排器、规划器、跨族批评者、git worktree 工作者）、330+ 提供商接入（含自动探测本地 Ollama/LM Studio/llama.cpp/vLLM）以及 6 个零凭据内置 MCP 预设。支持 Linux/macOS/Windows 安装脚本与 brew/scoop/cargo。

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

- 单一 daemon + 事件溯源 SQLite 日志，CLI/TUI/桌面/ACP/MCP 状态同步
- LINE#HASH 锚点编辑与变更前自动检查点
- 内置 /swarm 多代理协调（编排器/规划者/批评者/worker，文件锁与批评否决）
- 6 个零凭据内置 MCP 预设 + stdio/HTTP/SSE 外部 MCP 客户端

## 适用场景

- 在终端或桌面统一界面运行多模型编码代理
- 多代理并行任务在 git worktree 上协作并带批评否决
- 通过 MCP/ACP 与编辑器及工具生态集成

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Native Rust coding-agent harness: CLI, Ratatui TUI, Tauri v2 Desktop, MCP, ACP, and multi-agent /swarm on one event
> L17: Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. `fcode` compile
> L21: - **Zero-config launch, 330 providers:** Pick up existing env keys or local servers automatically (`Ollama`, `LM St

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fcode 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 159 --> 366
    line [176, 179, 189, 204, 348, 349]
```

2026-12-19 176 → 2026-12-24 349（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7c2073e5fa35` · [字段定义](../../DATASET.md)*
