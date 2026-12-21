# syuchua/zpi

⭐ 19 · Zig · MIT · 推送 2026-12-20 · [GitHub](https://github.com/syuchua/zpi) · [官网](https://zpi.yuchu.me) · 个人维护 · 中文 README

**Zig 原生终端编码 Agent：单二进制、OS 沙箱、零 Node 依赖**

以 Zig 0.17 编写的终端编码 Agent，提供 4.17 MB 独立二进制与全屏 TUI。内置多 Provider 引擎（OpenAI/Anthropic/Gemini 协议）、读写/bash/子代理等工具集、默认 workspace-write OS 沙箱（macOS Seatbelt、Linux Landlock/bwrap）、BM25 Context Mode 上下文索引与 /cost 缓存统计。支持 MCP 服务器、JSONL RPC 与 Zed ACP 接入、git worktree 并行子代理、官方纯 Zig 插件（LSP/记忆/渲染/浏览器）及可选 pi TypeScript 扩展宿主。安装走预构建脚本或 zig build 源码构建，面向终端开发者使用。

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

- 单二进制零 Node 依赖运行，支持 macOS/Linux glibc/musl 多平台
- 默认 OS 级沙箱（Seatbelt/Landlock/bwrap），可切 strict 模式与命令审批
- 纯 Zig BM25 Context Mode 将工具输出压缩为 ctx_N 索引可检索
- 支持 stdio/HTTP/SSE MCP 服务器、JSONL RPC SDK 与 Zed ACP 接入

## 适用场景

- 在终端里以 Agent 方式读写代码、运行命令、自动验证目标
- 通过 MCP 或 RPC/ACP 把编码 Agent 接入编辑器与自动化流程
- 用 git worktree 并行子代理批量处理代码任务
- 受限环境下需要沙箱隔离与本地零依赖运行编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An experimental terminal coding agent written in Zig 0.17.0.
> L91: - **Multi-Provider Engine & 3-Layer Model Catalog**: Native OpenAI (Chat Completions & Responses with `prompt_cache
> L92: - **Built-in Tools, Context Mode, Code Mode & Default OS Sandboxing**: Concurrent read-only tool batching (`read`, 

## 星数曲线

```mermaid
xychart-beta
    title "syuchua/zpi 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 8 --> 20
    line [9, 13, 16, 19]
```

2026-12-18 9 → 2026-12-21 19（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `86b210f0760f` · [字段定义](../../DATASET.md)*
