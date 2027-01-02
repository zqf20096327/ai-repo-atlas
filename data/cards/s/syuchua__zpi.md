# syuchua/zpi

⭐ 71 · Zig · MIT · 推送 2027-01-01 · [GitHub](https://github.com/syuchua/zpi) · [官网](https://zpiagent.com) · 个人维护 · 中文 README

**Zig 原生终端 coding agent：轻量沙箱执行代码任务**

用 Zig 0.17 编写的实验性终端 coding agent，同时提供 MCP server 与 JSONL RPC/ACP 接口。提供 OpenAI/Anthropic/Gemini 原生协议引擎、OS 级沙箱（macOS Seatbelt、Linux Landlock/bwrap）、纯 Zig BM25 Context Mode、并行 git-worktree 子代理与纯 Zig 可执行插件体系。以 2-3 MB 独立二进制分发，覆盖 macOS/Linux/Windows，也可从源码构建；Windows 无 OS 沙箱隔离。自述为独立实现，非 pi 的直接替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 2.18–3.24 MB 独立二进制，2.98 ms 启动，87.2 MiB 承载 32 会话
- 默认 workspace-write OS 沙箱（Seatbelt / Landlock / bwrap），可加严至 secure 模式
- MCP 客户端（stdio/HTTP/SSE）与内置沙箱 MCP server，含 RPC 与 Zed ACP 模式
- 纯 Zig BM25 Context Mode 将大体量工具输出转为可检索摘要

## 适用场景

- 在终端里以对话方式完成代码编辑、验证循环与 /rewind 回退
- 通过 MCP 或 RPC/ACP 把 agent 接入 Zed 等编辑器与自有工具链
- 在受限环境下需要 OS 沙箱约束 agent 文件与网络操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Zpi — Native Zig Terminal Coding Agent
> L3:  An experimental terminal coding agent written in Zig 0.17.0.
> L138: - **Multi-Provider Engine & 3-Layer Model Catalog**: Native OpenAI (Chat Completions & Responses with `prompt_cach

## 星数曲线

```mermaid
xychart-beta
    title "syuchua/zpi 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 77
    line [9, 13, 16, 19, 21, 24, 26, 36, 52, 69, 70, 71, 71]
```

2026-12-18 9 → 2027-01-02 71（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `84aa89e77651` · [字段定义](../../DATASET.md)*
