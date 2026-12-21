# griffinwork40/agent-afk

⭐ 70 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/griffinwork40/agent-afk) · [官网](https://agentafk.com) · 个人维护

**可无人值守运行的自主编码 agent CLI，完成后通知你**

以 npm 全局包形式分发的自主编码 agent：提供 REPL、一次性命令、headless daemon、Telegram bot 四种使用界面，共享同一会话管理器。可分派长任务给 daemon 后台运行，通过 send_telegram 在完成后通知用户，并输出每一步的执行记录；不确定时停下询问而非猜测。跨会话记忆分热记忆（markdown 注入系统提示）与 SQLite FTS5 事实档案两层，内置 /mint、/diagnose 等编排技能与子 agent 后台任务。需 Node 22.22.2–22.x / 24.15–24.x / 26+，Apache-2.0 许可。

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

- 四种界面共享同一会话管理器：REPL、一次性命令、headless daemon、Telegram bot
- 跨会话记忆：热记忆 markdown + SQLite FTS5 可全文检索的事实档案
- 模型槽可重绑，local 槽可指向 Ollama/LM Studio 等 OpenAI 兼容后端
- 本地优先，无遥测，状态全部存于 ~/.afk/

## 适用场景

- 启动一个功能开发任务后离开，等 daemon 完成后收到通知
- 从手机通过 Telegram 向 agent 下达和跟进编码任务
- 多个 agent 并行尝试不同实现方案并按测试/lint 结果择优

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L39: - **Chat from your terminal** — `afk` for an interactive REPL with full tool access (god of your computer).
> L42: - **Built-in orchestration skills** — `/mint`, `/diagnose`, `/spec`, `/research`, `/ship`, `/review` dispatch subag
> L123: ## Models

## 星数曲线

```mermaid
xychart-beta
    title "griffinwork40/agent-afk 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 63 --> 71
    line [64, 66, 67, 68, 69, 70, 70]
```

2026-11-22 64 → 2026-12-21 70（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5b786f933846` · [字段定义](../../DATASET.md)*
