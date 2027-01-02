# ftooling/fcode

⭐ 374 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/ftooling/fcode) · [官网](https://ftooling.dev/fcode/) · 个人维护

**Rust 编写的本地优先编码代理工具：CLI/TUI/桌面端**

fcode 是用 Rust 编写的开源本地优先编码代理，可在终端、桌面应用或编辑器中使用，会话默认存储在本机。支持多形态入口（CLI、Ratatui TUI、Tauri v2 桌面应用），命令在 OS 级沙箱中运行（Linux Landlock、macOS Seatbelt、Windows AppContainer），编辑基于 LINE#HASH 锚点可撤销，/swarm 支持多 agent 协作，扩展机制包括 Skills、插件、MCP 服务器，编辑器经 ACP 接入。提供 npm/Homebrew/Scoop/安装脚本等多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、TUI 与桌面端共享同一 daemon 与会话
- 命令在 OS 沙箱中运行：Landlock/Seatbelt/AppContainer
- /swarm 多 agent 协作：计划-批评-分工
- 本地模型经 Ollama/LM Studio/llama.cpp/vLLM 接入，/connect 提供商列表

## 适用场景

- 在终端中对当前工作区运行编码代理
- 在沙箱中安全执行代理生成的命令
- 用本地模型离线运行编码代理
- 多 agent 分工处理复杂改动

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: fcode is an open source, local-first coding agent written in Rust. Use it in the terminal, as a desktop app, or fro
> L85: - **Extend it.** Skills, plugins and MCP servers. Editors connect through ACP.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9e5e6ea5d857` · [字段定义](../../DATASET.md)*
