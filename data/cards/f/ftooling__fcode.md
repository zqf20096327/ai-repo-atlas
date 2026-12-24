# ftooling/fcode

⭐ 349 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**Rust 原生编码代理 harness：CLI/TUI/桌面 + MCP/ACP/多代理**

以单一 Rust 工作区构建的编码代理 harness：一个 daemon 维护 append-only SQLite 事件日志，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP 服务器基于同一日志保持同步。文件写入使用 LINE#HASH 锚点并在变更前自动生成检查点；内置 /swarm 编排（orchestrator/planner/critic/git worktree worker）；自动探测本地 Ollama/LM Studio/llama.cpp/vLLM，或通过 /connect 目录接入云端服务商；附 6 个零凭据内置 MCP preset 与外部 MCP 客户端。安装脚本覆盖 Linux/macOS/Windows，另有 brew/scoop/cargo 与桌面安装包。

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

- 单一 daemon + append-only SQLite 日志驱动多界面同步
- LINE#HASH 锚点编辑与自动检查点（声称 57,201 edits/s）
- 内置 /swarm 多代理协调，含 critic veto 与文件锁
- 330 个服务商目录，自动探测 Ollama/LM Studio/llama.cpp/vLLM 本地服务

## 适用场景

- 在终端或桌面中以 CLI/TUI 运行编码代理
- 接入本地或云端 LLM 服务商进行代码编辑任务
- 用多代理 swarm 在 git worktree 上并行开发
- 通过 MCP/ACP 与编辑器及其他工具集成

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6f1497e3d42e` · [字段定义](../../DATASET.md)*
