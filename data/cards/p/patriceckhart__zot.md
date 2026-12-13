# patriceckhart/zot

⭐ 377 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/patriceckhart/zot) · [官网](https://zot.sh) · 个人维护

**Go 编写的轻量编码 agent 运行框架（harness）**

用 Go 编写的编码 agent harness，编译为单个静态二进制，支持 30+ 模型服务商接入。内置读/写/编辑/bash/glob 工具，提供 TUI/print/json 三种运行模式、Telegram bot、经 subprocess+JSON-RPC 的多语言扩展机制，以及基于 AGENTS.md 的持久指令与 SKILL.md 可复用指令。通过 zot continuous run 提供崩溃可恢复的持久化运行，状态存储支持本地 journal、SQLite 或外部 PostgreSQL（实验性）。订阅登录复用 Claude Code/Codex 等已发布 OAuth 客户端 ID，README 注明可能违反服务商条款。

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

- 单个静态二进制，内置 30+ provider 与基础工具
- 三种运行模式（TUI/print/json）与内置 Telegram bot
- 崩溃可恢复的持久化连续运行（journal/SQLite/PostgreSQL 后端）
- 任意语言扩展（subprocess + JSON-RPC）与离线内嵌文档

## 适用场景

- 在终端中运行编码 agent 完成代码任务
- 通过 Telegram bot 远程驱动编码 agent
- 长时间运行且中断后可恢复的 agent 任务编排

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Yet another coding agent harness, lightweight and written (vibe-slopped) in go.
> L16: - built-in providers for Anthropic, OpenAI/Codex/Responses, Kimi, DeepSeek, Google Gemini/Vertex, GitHub Copilot, B

## 星数曲线

```mermaid
xychart-beta
    title "patriceckhart/zot 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13"]
    y-axis "stars" 367 --> 378
    line [368, 370, 371, 372, 371, 372, 373, 374, 377, 377]
```

2026-11-14 368 → 2026-12-13 377（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `568b20235063` · [字段定义](../../DATASET.md)*
