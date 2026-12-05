# patriceckhart/zot

⭐ 374 · Go · MIT · 推送 2026-12-03 · [GitHub](https://github.com/patriceckhart/zot) · [官网](https://zot.sh) · 个人维护

**Go 编写的轻量编码 agent 运行框架，面向开发者**

用 Go 编写、编译为单个静态二进制的编码 agent harness。内置 30+ 模型提供方接入、读写/编辑/bash/glob 等内置工具、三种运行模式（交互式 TUI/print/json）、Telegram bot、JSON-RPC 子进程扩展机制，以及通过 AGENTS.md/SKILL.md 的持久指令与技能机制。提供 zot continuous 命令的崩溃可恢复持久化运行（本地 journal、SQLite 或外接 PostgreSQL）。安装途径包括一键脚本、go install、源码构建与预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态二进制，内置 30+ provider 支持
- 三种运行模式与内置读/写/编辑/bash/glob 工具
- 崩溃可恢复的 durable 运行，支持 journal/SQLite/PostgreSQL 后端
- 内置 Telegram bot 与 JSON-RPC 子进程扩展机制

## 适用场景

- 在终端通过 TUI 与多种模型提供方进行编码协作
- 用 Telegram bot 远程驱动编码 agent
- 需要中断后可恢复的长时 agent 任务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: Yet another coding agent harness, lightweight and written (vibe-slopped) in go.
> L16: - built-in providers for Anthropic, OpenAI/Codex/Responses, Kimi, DeepSeek, Google Gemini/Vertex, GitHub Copilot, B
> L25: - durable, crash-recoverable runs in a persistent local store via `zot continuous run`, or hosted for multiple clie

## 星数曲线

```mermaid
xychart-beta
    title "patriceckhart/zot 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 349 --> 376
    line [354, 351, 362, 367, 368, 370, 371, 372, 371, 372, 373, 374, 374]
```

2026-11-02 354 → 2026-12-05 374（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7c2437cd78c7` · [字段定义](../../DATASET.md)*
