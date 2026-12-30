# syuchua/zpi

⭐ 69 · Zig · MIT · 推送 2026-12-29 · [GitHub](https://github.com/syuchua/zpi) · [官网](https://zpiagent.com) · 个人维护 · 中文 README

**给开发者的 Zig 原生终端编码 Agent，附 MCP 服务端**

用 Zig 0.17 编写的实验性终端编码 Agent，提供全屏 TUI、内联 diff、文件系统检查点与回退、后台任务、git worktree 并行子 Agent 等工具能力。内置 OpenAI/Anthropic/Gemini 三类 API 引擎与模型目录，首次运行向导支持选择提供方、API key 或 OAuth 登录。默认启用 OS 级沙箱（macOS Seatbelt、Linux Landlock/bwrap）。以 2.18–3.24 MB 独立二进制分发，支持 shell 安装器、PowerShell 安装与源码构建（需 Zig 0.17.0）；Windows 无沙箱限制且有功能限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 2.18–3.24 MB 独立二进制，支持 macOS/Linux/Windows x64
- 默认 workspace-write OS 沙箱（Seatbelt/Landlock/bwrap），可 --sandbox off 或 --security secure
- MCP 客户端（stdio/Streamable HTTP/SSE）与内置 OAuth 2.1 MCP 服务端
- 纯 Zig 可执行 worker 插件（LSP/memory/render/browser/web），零 Node.js 依赖

## 适用场景

- 在终端里通过自然语言完成读写代码、运行命令等编码任务
- 为编辑器（如 Zed）提供 ACP 协议的 Agent 后端
- 把项目上下文以 MCP 服务端形式暴露给其他工具
- 复用已有 pi 配置或自定义 API 中转接入模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An experimental terminal coding agent written in Zig 0.17.0.
> L128: - **Multi-Provider Engine & 3-Layer Model Catalog**: Native OpenAI (Chat Completions & Responses with `prompt_cach
> L129: - **Built-in Tools, Context Mode, Code Mode & Default OS Sandboxing**: Concurrent read-only tool batching (`read`,

## 星数曲线

```mermaid
xychart-beta
    title "syuchua/zpi 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3 --> 75
    line [9, 13, 16, 19, 21, 24, 26, 36, 52, 69]
```

2026-12-18 9 → 2026-12-30 69（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bb77f093da4a` · [字段定义](../../DATASET.md)*
