# syuchua/zpi

⭐ 26 · Zig · MIT · 推送 2026-12-24 · [GitHub](https://github.com/syuchua/zpi) · [官网](https://zpi.yuchu.me) · 个人维护

**Zig 编写的终端编码 agent，供开发者以 CLI 完成编码任务**

以 Zig 0.17 编写的实验性终端编码 agent，提供预编译二进制安装与源码构建两条路径。内置 TUI、内联 diff、文件读写与 bash 等工具、OS 级沙箱（macOS Seatbelt、Linux Landlock/bwrap）、BM25 Context Mode 索引、git worktree 并行子 agent、MCP 与 JSONL RPC/ACP 协议支持，以及官方纯 Zig 插件（LSP、memory、browser 等）。通过 OpenAI/Anthropic/Gemini 等多家 API 接入模型，README 标注为实验性项目，Windows 无沙箱限制。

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

- 单文件原生二进制（约 4.5–5.6 MB），支持 macOS/Linux/Windows 多平台预编译包
- 默认 workspace-write OS 沙箱（Seatbelt/Landlock/bwrap），支持 --security secure 强化
- 原生接入 OpenAI、Anthropic Messages、Gemini SSE 三类 API，支持 OAuth 与 API key 登录
- MCP（stdio/HTTP/SSE）、JSONL RPC、Zed ACP 协议与纯 Zig 可执行插件体系

## 适用场景

- 在终端中让 agent 读写文件、运行命令并自动验证完成编码任务
- 通过 MCP/ACP 将编码 agent 接入编辑器工作流
- 用 git worktree 并行子 agent 批量处理多分支改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Zpi — Native Zig Terminal Coding Agent
> L3:  An experimental terminal coding agent written in Zig 0.17.0.
> L113: - **Built-in Tools, Context Mode, Code Mode & Default OS Sandboxing**: Concurrent read-only tool batching (`read`,

## 星数曲线

```mermaid
xychart-beta
    title "syuchua/zpi 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8 --> 25
    line [9, 13, 16, 19, 21, 24, 24]
```

2026-12-18 9 → 2026-12-24 24（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `acb3193b7cc3` · [字段定义](../../DATASET.md)*
