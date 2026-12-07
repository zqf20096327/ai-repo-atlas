# patriceckhart/zot

⭐ 374 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/patriceckhart/zot) · [官网](https://zot.sh) · 个人维护

**给开发者的轻量 Go 编码 agent 运行框架（单二进制 CLI）**

用 Go 编写的编码 agent 框架，以单个静态二进制分发，无额外运行时依赖。内置读取、写入、编辑、bash、glob 等工具，提供交互 TUI、print、json 三种运行模式；支持 30+ 模型服务商接入、AGENTS.md 持久指令与 SKILL.md 可复用指令、任意语言子进程 JSON-RPC 扩展、Telegram bot，以及可中断恢复的持续运行（本地 journal/SQLite 或可选 PostgreSQL 后端，实验性）。通过脚本、go install、源码或预编译二进制安装。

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

- 单个静态二进制，跨 Linux/macOS/Windows（amd64/arm64）分发
- 内置 30+ 提供商接入，含订阅 OAuth 登录与令牌自动刷新
- AGENTS.md 持久指令与 SKILL.md 可复用技能机制
- zot continuous 提供崩溃可恢复的持久化运行（实验性）

## 适用场景

- 在终端里以 TUI 方式运行编码 agent 修改代码
- 通过脚本以 headless/json 模式调用 agent
- 用 Telegram bot 远程驱动长时间运行的 agent 任务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: Yet another coding agent harness, lightweight and written (vibe-slopped) in go.
> L16: - built-in providers for Anthropic, OpenAI/Codex/Responses, Kimi, DeepSeek, Google Gemini/Vertex, GitHub Copilot, B
> L25: - durable, crash-recoverable runs in a persistent local store via `zot continuous run`, or hosted for multiple clie

## 星数曲线

```mermaid
xychart-beta
    title "patriceckhart/zot 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 349 --> 376
    line [351, 362, 367, 368, 370, 371, 372, 371, 372, 373, 374, 374]
```

2026-11-07 351 → 2026-12-07 374（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ad8dc2ec47f1` · [字段定义](../../DATASET.md)*
