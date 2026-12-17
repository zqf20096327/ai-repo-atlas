# patriceckhart/zot

⭐ 379 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/patriceckhart/zot) · [官网](https://zot.sh) · 个人维护

**Go 编写的轻量 coding agent harness，单静态二进制接入 30+ 模型提供商**

zot 是一个用 Go 编写的 coding agent harness，编译为单一静态二进制，提供交互式 TUI、print 和 json 三种运行模式。内置读写编辑 bash 等工具，支持 30+ 模型提供商（Anthropic、OpenAI、DeepSeek、Ollama 等），支持 AGENTS.md 持久指令与 SKILL.md 可复用技能。特色包括崩溃可恢复的持久化连续运行（本地 journal/SQLite 或 PostgreSQL 后端）、Telegram bot、任意语言的 JSON-RPC 扩展机制。安装覆盖 macOS/Linux/Windows 的一行命令脚本、go install、源码构建和预编译二进制；OAuth 流复用 Claude Code/Codex CLI 等已发布 client ID，README 自行提示可能违反提供商服务条款。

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

- 单一静态二进制，内置 30+ 提供商与读写编辑 bash 等工具
- 持久化崩溃可恢复运行，支持 journal/SQLite/PostgreSQL 后端
- 任意语言 JSON-RPC 扩展与 Telegram bot 集成
- AGENTS.md 持久指令与 SKILL.md 可复用技能机制

## 适用场景

- 在终端中通过多个模型提供商运行 coding agent 任务
- 需要中断后可恢复的长时 agent 运行
- 通过 Telegram bot 远程驱动编码代理
- 自定义模型接入与扩展工具链

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Yet another coding agent harness, lightweight and written (vibe-slopped) in go.
> L15: - one static binary.
> L16: - built-in providers for Anthropic, OpenAI/Codex/Responses, Kimi, DeepSeek, Google Gemini/Vertex, GitHub Copilot, B
> L25: - durable, crash-recoverable runs in a persistent local store via `zot continuous run`, or hosted for multiple clie

## 星数曲线

```mermaid
xychart-beta
    title "patriceckhart/zot 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-17"]
    y-axis "stars" 369 --> 379
    line [370, 371, 372, 371, 372, 373, 374, 377, 378]
```

2026-11-18 370 → 2026-12-17 378（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e51c929693fc` · [字段定义](../../DATASET.md)*
