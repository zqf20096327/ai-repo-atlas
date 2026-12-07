# griffinwork40/agent-afk

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/griffinwork40/agent-afk) · [官网](https://agentafk.com) · 个人维护

**可离开键盘的自主编码 agent：跑任务、自验证、发消息通知**

基于 Node 的 CLI 编码 agent 框架：提供一次性对话、交互式 REPL、无头 daemon、Telegram bot 四个表面，共享同一会话管理器与跨会话记忆（热记忆 Markdown + SQLite 事实档案）。任务完成后生成 append-only 追踪记录与人类可读回执，含工具调用、门控决策与成本。默认用 Anthropic 模型，也支持 OpenAI 与本地模型（如 Ollama）。无逐步工具审批流程，定位为无人值守场景；数据本地存储，无远程遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个表面（REPL/one-shot/daemon/Telegram）共享同一会话管理器与记忆
- 每次运行生成 append-only 追踪与回执，可审计工具调用与成本
- 热记忆 + FTS5 SQLite 事实档案的跨会话记忆机制
- afk farm 在并行 worktree 中派生 N 个 agent 并按测试/lint 评分

## 适用场景

- 把长任务交给 daemon 过夜运行，完成后手机收到通知
- 事后审计 agent 运行回执，核验每步工具调用与决策
- 用 Telegram 在手机上继续与编码 agent 会话
- 对同一任务并行派生多个 agent 方案并自动评分选优

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **This is an autonomous coding agent.** I built this because I was frustrated with Claude and all of the mainstream 
> L46: - **Hand long work off to a daemon** — `afk daemon` runs headless. Pair it with `send_telegram` and you get pings o

## 星数曲线

```mermaid
xychart-beta
    title "griffinwork40/agent-afk 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 60 --> 69
    line [61, 63, 64, 66, 67, 68, 68]
```

2026-11-07 61 → 2026-12-07 68（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2f955cd39f8c` · [字段定义](../../DATASET.md)*
