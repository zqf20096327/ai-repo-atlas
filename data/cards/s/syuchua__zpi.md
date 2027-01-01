# syuchua/zpi

⭐ 71 · Zig · MIT · 推送 2026-12-31 · [GitHub](https://github.com/syuchua/zpi) · [官网](https://zpiagent.com) · 个人维护 · 中文 README

**为开发者提供 Zig 编写的原生终端编码 Agent 与 MCP 服务端**

用 Zig 0.17.0 编写的终端编码 Agent，以独立二进制发布（macOS/Linux/Windows，含 headless 构建），首启向导选择模型提供商并配置 API key 或 OAuth。核心机制包括默认 workspace-write OS 沙箱（macOS Seatbelt、Linux Landlock/bwrap）、纯 Zig BM25 Context Mode、并行 git-worktree 子 Agent、MCP 客户端/服务端、RPC/ACP 模式与原子自更新。Windows 上无 OS 沙箱并显示警告；源码构建需要 Zig 0.17.0。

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

- 预构建独立二进制（1.73–3.24 MB），提供 shell/PowerShell 安装器与原子自更新
- 默认 OS 级沙箱（Seatbelt/Landlock/bwrap），支持 secure 严格模式与工具审批
- 多提供商引擎：OpenAI、Anthropic Messages、Gemini 原生协议及自定义 OpenAI 兼容端点
- MCP 客户端与内置 MCP 服务端，另提供 RPC 与 Zed ACP 模式及纯 Zig 插件体系

## 适用场景

- 在终端中运行编码 Agent 读写代码、执行命令并生成 diff
- 接入自定义 API 中转或 OpenAI 兼容端点使用自有模型
- 通过 MCP 服务端或 RPC/ACP 模式接入编辑器与外部工具
- 在资源受限环境下运行占用较小的多会话 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An experimental terminal coding agent written in Zig 0.17.0.
> L138: - **Multi-Provider Engine & 3-Layer Model Catalog**: Native OpenAI (Chat Completions & Responses with `prompt_cach
> L139: - **Built-in Tools, Context Mode, Code Mode & Default OS Sandboxing**: Concurrent read-only tool batching (`read`,

## 星数曲线

```mermaid
xychart-beta
    title "syuchua/zpi 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 77
    line [9, 13, 16, 19, 21, 24, 26, 36, 52, 69, 70, 71]
```

2026-12-18 9 → 2027-01-01 71（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9743637112df` · [字段定义](../../DATASET.md)*
