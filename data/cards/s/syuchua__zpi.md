# syuchua/zpi

⭐ 26 · Zig · MIT · 推送 2026-12-25 · [GitHub](https://github.com/syuchua/zpi) · [官网](https://zpiagent.com) · 个人维护 · 中文 README

**终端编码 Agent 与 MCP 服务器：本地原生二进制驱动开发流程**

用 Zig 0.17 编写的终端编码 Agent，发布 4.5–5.6 MB 独立二进制，自称启动 2.73 ms、峰值内存 2.16 MiB。首启向导引导配置 OpenAI/Anthropic/Gemini/Codex/Copilot/OpenRouter 等 provider，支持 API key 与 OAuth 登录。内置读写/搜索/后台任务等工具，默认以 OS 级沙箱（macOS Seatbelt、Linux Landlock/bwrap）运行；提供 MCP 客户端与服务器、JSONL RPC、Zed ACP 协议及纯 Zig 插件体系。Windows 预览版无沙箱隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4.5–5.6 MB 独立二进制，覆盖 macOS/Linux/Windows x64（预览）
- MCP 客户端与带 OAuth 2.1 的内置 MCP 服务器
- 默认 OS 沙箱隔离（Seatbelt/Landlock/bwrap），可选 strict 模式
- 纯 Zig 可执行插件（LSP/记忆/渲染/浏览器/Web）与并行 git-worktree 子 Agent

## 适用场景

- 在终端里通过 LLM Agent 读写代码与执行工具
- 把本地工具以 MCP 服务器形式接入编辑器或其他客户端
- 通过 Zed 等编辑器的 ACP 协议使用 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An experimental terminal coding agent written in Zig 0.17.0.
> L125: - **Multi-Provider Engine & 3-Layer Model Catalog**: Native OpenAI (Chat Completions & Responses with `prompt_cach
> L126: - **Built-in Tools, Context Mode, Code Mode & Default OS Sandboxing**: Concurrent read-only tool batching (`read`,

## 星数曲线

```mermaid
xychart-beta
    title "syuchua/zpi 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 27
    line [9, 13, 16, 19, 21, 24, 26, 26]
```

2026-12-18 9 → 2026-12-26 26（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9b7fe4c7843a` · [字段定义](../../DATASET.md)*
