# patriceckhart/zot

⭐ 372 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/patriceckhart/zot) · [官网](https://zot.sh) · 个人维护

**面向开发者的 Go 语言轻量编码 Agent 运行壳（harness）**

以单个静态二进制分发的编码 agent 工具：内置 30+ 模型服务商接入、读写/编辑/bash/glob 等内置工具、三种运行模式（TUI/print/json）、Telegram bot，以及通过子进程加 JSON-RPC 的任意语言扩展机制。支持 AGENTS.md 常驻指令与 SKILL.md 可复用技能，提供可崩溃恢复的持续运行模式（本地 journal/SQLite 或可选 PostgreSQL 后端）。安装方式包括安装脚本、go install、源码构建与预编译二进制；订阅登录复用各家 CLI 的 OAuth 流程，README 提示该方式可能违反服务商条款。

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

- 单静态二进制，内置 30+ 模型服务商支持
- 三种运行模式：交互 TUI、print、json
- 可崩溃恢复的持续运行，支持本地/SQLite/PostgreSQL 存储
- 扩展任意语言经子进程 JSON-RPC 接入，默认不装

## 适用场景

- 在终端以交互或脚本方式运行编码 agent
- 通过 Telegram bot 远程驱动编码任务
- 需要长时间、可中断恢复的 agent 任务编排

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: Yet another coding agent harness, lightweight and written (vibe-slopped) in go.
> L16: - built-in providers for Anthropic, OpenAI/Codex/Responses, Kimi, DeepSeek, Google Gemini/Vertex, GitHub Copilot, B
> L18: - three run modes (interactive tui, print, json).

## 星数曲线

```mermaid
xychart-beta
    title "patriceckhart/zot 星数(近 15 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-01"]
    y-axis "stars" 349 --> 374
    line [351, 353, 354, 353, 354, 351, 362, 367, 368, 370, 371, 372, 371, 372, 372]
```

2026-10-29 351 → 2026-12-01 372（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `12c9e947b4ef` · [字段定义](../../DATASET.md)*
