# croutoncreations/redline

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/croutoncreations/redline) · [官网](https://croutonhq.com/redline) · 组织维护

**调度器：在订阅配额过期前排队并执行 coding agent 任务**

面向付费使用 Codex 或 Claude 订阅的开发者：监控 5 小时/每周配额窗口，在配额将闲置或临近重置时按策略（RUN/WAIT/UNKNOWN，附解释）派发排队任务到 Codex CLI、Claude Code、Pi、Hermes 等命令行 harness。任务在 Git worktree 或 DevX 会话中隔离运行，保留结果、工件与日志；默认不开启自动派发，保留可配置的预留额度。本机运行（SQLite + 回环服务），无云端与遥测，提供 macOS 菜单栏应用与跨平台 CLI/服务、HTTP API 与 MCP server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 监控 5 小时/每周配额窗口，按 pace gap 策略决定 RUN/WAIT 并记录每条决策理由
- 任务在 Git worktree/DevX 会话隔离运行，保留结果、工件与日志
- Firesale 临近重置加速执行，可选兑换即将过期的 banked resets 与月度 API credits
- 内置 MCP server 与 Claude Code 本地插件，agent 可查询配额、入队、询问调度原因

## 适用场景

- 在订阅配额被浪费前排队跑测试补齐、重构、依赖升级、文档整理
- 夜间让 Linux 服务器无头派发积压的 agent 任务
- 通过 MCP 在与 coding agent 对话中直接查询配额与队列

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Redline watches your Codex and Claude allowances and dispatches queued agent jobs when there's
> L43: - **Works with your agents.** Codex CLI, Claude Code, Pi, Hermes, or any command. Redline does
> L147: 1. **Monitor.** Redline reads the same 5-hour and weekly windows your CLIs see, reusing a local

## 星数曲线

```mermaid
xychart-beta
    title "croutoncreations/redline 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-05", "2026-12-13", "2026-12-23"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-24 30 → 2026-12-23 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4c5982e9ec74` · [字段定义](../../DATASET.md)*
