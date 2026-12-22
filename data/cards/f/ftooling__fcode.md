# ftooling/fcode

⭐ 204 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**给开发者的原生 Rust coding-agent：CLI/TUI/桌面与多智能体协同**

以单一原生 Rust 工作区实现的 coding-agent harness：一个 daemon 持有 append-only SQLite 日志，CLI、Ratatui TUI、Tauri v2 桌面应用、ACP 编辑器客户端与 MCP server 基于同一日志保持同步。内置 /swarm 编排（orchestrator、planner、critic 与 git worktree worker）、LINE#HASH 文件写入锚点与自动检查点、6 个零凭据内部 MCP 预设及远程 MCP 接入。启动自动探测环境密钥与本地服务，/connect 目录可连接 330 个 provider。提供 Linux/macOS/Windows 安装脚本、brew/scoop/cargo 及桌面安装包。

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

- CLI、TUI、桌面、ACP、MCP 共享单一事件溯源引擎
- 零配置探测 Ollama/LM Studio/llama.cpp/vLLM 等本地服务，/connect 目录覆盖 330 个 provider
- 内置 /swarm 多智能体协同：逻辑文件锁与 critic 否决
- 每次写入带 LINE#HASH 锚点与变异前自动检查点

## 适用场景

- 在终端或桌面中用编码 agent 完成代码修改任务
- 多智能体并行处理跨文件改动并保留审计日志
- 接入本地推理服务或云端 LLM API 驱动编码流程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Native Rust coding-agent harness: CLI, Ratatui TUI, Tauri v2 Desktop, MCP, ACP, and multi-agent /swarm on one event
> L17: Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. `fcode` compile
> L21: - **Zero-config launch, 330 providers:** Pick up existing env keys or local servers automatically (`Ollama`, `LM St

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fcode 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 174 --> 206
    line [176, 179, 189, 204]
```

2026-12-19 176 → 2026-12-22 204（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0e8eedf8189e` · [字段定义](../../DATASET.md)*
