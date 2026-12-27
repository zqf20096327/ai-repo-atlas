# syuchua/zpi

⭐ 36 · Zig · MIT · 推送 2026-12-26 · [GitHub](https://github.com/syuchua/zpi) · [官网](https://zpiagent.com) · 个人维护 · 中文 README

**Zig 原生终端编码 Agent 与 MCP 服务器：轻量二进制、OS 沙箱**

用 Zig 0.17 编写的实验性终端编码 agent，提供约 5 MB 独立二进制、全屏 TUI、内联 diff、文件系统检查点与回滚、git worktree 并行子 agent，以及 stdio/HTTP/SSE 的 MCP 客户端与内置 MCP 服务器。默认启用 workspace-write OS 沙箱（macOS Seatbelt、Linux Landlock/bwrap），Windows 无沙箱。支持源码构建与预编译安装包安装，纯 Zig 可执行插件系统，另提供可选浏览器 UI 插件与 WASM Playground。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Zig 原生实现：约 5 MB 独立二进制、毫秒级启动、低内存占用
- 默认 OS 级沙箱（Seatbelt/Landlock/bwrap），可 --security secure 加固
- 内置 MCP 客户端（stdio/HTTP/SSE）与沙箱化 MCP 服务器
- 纯 Zig 可执行插件系统（LSP、memory、render、browser、web）

## 适用场景

- 在终端中以 TUI 方式进行 AI 辅助编码与会话管理
- 为编辑器（如 Zed）或脚本提供 ACP/RPC 接入的编码 agent
- 以 MCP 服务器形式向外暴露 agent 工具能力
- 在 macOS/Linux 上以沙箱方式运行具备文件写入权限的 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An experimental terminal coding agent written in Zig 0.17.0.
> L128: - **Built-in Tools, Context Mode, Code Mode & Default OS Sandboxing**: Concurrent read-only tool batching (`read`,

## 星数曲线

```mermaid
xychart-beta
    title "syuchua/zpi 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 7 --> 38
    line [9, 13, 16, 19, 21, 24, 26, 36]
```

2026-12-18 9 → 2026-12-27 36（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `228071162e8e` · [字段定义](../../DATASET.md)*
