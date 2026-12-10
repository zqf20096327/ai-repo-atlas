# griffinwork40/agent-afk

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/griffinwork40/agent-afk) · [官网](https://agentafk.com) · 个人维护

**可离开键盘的自主编码 agent 守护进程，完成后通知用户**

一个以 npm 包分发的开源（Apache-2.0）命令行 agent 框架，围绕 Claude Code / Codex 等已有编码 agent 运行：提供一次性 chat、交互式 REPL、无头 daemon 和 Telegram bot 四种界面，共享同一会话管理器与跨会话记忆（hot memory + SQLite FTS5 档案）。每次运行生成 append-only 审计轨迹，可通过 afk trace 回看工具调用与决策；不确定时停下询问而非猜测。需 Node 22+/24+/26+，状态存于本地 ~/.afk/，无远程遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种界面（chat/REPL/daemon/Telegram）共享同一会话与记忆
- append-only 运行轨迹与 afk trace 可读回执（工具调用、gate 决策、成本）
- 跨会话记忆：hot markdown 注入 + SQLite FTS5 全文检索档案
- 模型槽位可重绑定到任意 OpenAI 兼容端点，包括本地模型

## 适用场景

- 把长任务交给 daemon 跑过夜，手机 Telegram 收完成通知
- 审计 agent 每一步做了什么、等自己做什么
- 在多个 agent 并行方案中按测试/lint 评分选出结果
- 迁移 Claude Code / Codex 已有插件、技能与 MCP 配置

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L45: - **Chat from your terminal** — `afk chat "..."` for one-shot, `afk` for an interactive REPL with full tool access 
> L46: - **Hand long work off to a daemon** — `afk daemon` runs headless. Pair it with `send_telegram` and you get pings o
> L159: MCP servers (tool-providing plugins over stdio/HTTP) — see `docs/mcp.md` for config, transports, OAuth, and securi

## 星数曲线

```mermaid
xychart-beta
    title "griffinwork40/agent-afk 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-16", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-10"]
    y-axis "stars" 62 --> 69
    line [63, 64, 66, 67, 68, 68]
```

2026-11-11 63 → 2026-12-10 68（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `45a82953e776` · [字段定义](../../DATASET.md)*
