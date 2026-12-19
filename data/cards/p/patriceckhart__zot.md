# patriceckhart/zot

⭐ 379 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/patriceckhart/zot) · [官网](https://zot.sh) · 个人维护

**Go 编写的轻量编码 agent 运行外壳，单二进制接入 30+ 模型商**

用 Go 编写的编码 agent harness，编译为单个静态二进制，提供 TUI/print/JSON 三种运行模式。内置 read/write/edit/bash/glob 工具，支持 30+ 模型提供商内置接入，凭据支持 API key、OAuth 订阅登录与环境变量多级查找。通过 AGENTS.md 提供持久指令、SKILL.md 提供可复用指令，`zot continuous run` 提供崩溃可恢复的持久化运行，数据存于本地 journal/SQLite 或可选 PostgreSQL。内置 Telegram bot，扩展通过子进程 JSON-RPC 以任意语言实现。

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

- 单静态二进制，内置 30+ 提供商接入
- 三种运行模式：交互 TUI、print、json
- 崩溃可恢复的持久化连续运行（journal/SQLite/PostgreSQL 后端）
- 子进程 JSON-RPC 扩展机制，任意语言可用

## 适用场景

- 在终端用编码 agent 完成读写与 bash 操作
- 通过 Telegram bot 远程驱动编码任务
- 需要中断后可恢复的长时 agent 运行
- 以 JSON 模式将 agent 集成到脚本或流水线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Yet another coding agent harness, lightweight and written (vibe-slopped) in go.
> L16: - built-in providers for Anthropic, OpenAI/Codex/Responses, Kimi, DeepSeek, Google Gemini/Vertex, GitHub Copilot, B
> L25: - durable, crash-recoverable runs in a persistent local store via `zot continuous run`, or hosted for multiple clie

## 星数曲线

```mermaid
xychart-beta
    title "patriceckhart/zot 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 370 --> 380
    line [371, 372, 371, 372, 373, 374, 377, 378, 379, 379]
```

2026-11-20 371 → 2026-12-19 379（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4a764a61e026` · [字段定义](../../DATASET.md)*
