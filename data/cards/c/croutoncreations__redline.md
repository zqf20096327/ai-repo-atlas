# croutoncreations/redline

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/croutoncreations/redline) · [官网](https://croutonhq.com/redline) · 个人维护

**为订阅用户排队并在配额过期前调度运行 AI 编码代理任务**

Redline 监控 Codex 与 Claude 订阅的 5 小时/每周配额窗口，将测试补齐、重构、依赖升级等积压任务排队，在配额将闲置或临近重置时调用用户的编码代理 CLI（Codex CLI、Claude Code、Pi 等）执行。每次决策记录 RUN/WAIT/UNKNOWN 及理由；默认关闭自动派发并保留配额预留额；任务在 Git worktree 或 DevX 会话中隔离运行并留存结果与日志。本地运行（SQLite，无云服务），提供 macOS 菜单栏应用与跨平台 CLI/无头服务，并内置 MCP server 供代理查询与添加任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监控 5 小时与每周配额窗口，按 pace gap 决定派发并解释每次 RUN/WAIT
- 支持 Codex CLI、Claude Code、Pi、Hermes 或任意命令作为执行 harness
- 任务在 Git worktree/DevX 会话隔离运行，保留结果、artifacts 与日志
- 内置 MCP server 与本地 Claude Code 插件，代理可在会话内查询配额与排队任务

## 适用场景

- 在订阅配额重置前消化测试补齐、重构、依赖升级等积压任务
- 在 Linux 服务器上无头运行，夜间派发排队任务
- 在订阅月度 API 信用过期前将其消耗在排队任务上
- 通过 MCP 让编码代理在对话中查看调度等待原因并添加任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L47: - **Works with your agents.** Codex CLI, Claude Code, Pi, Hermes, or any command. Redline does
> L48:  not replace your harness; it decides when to launch it.
> L199: Redline ships an MCP server so Codex, Claude Code, or Pi can check allowance, inspect the queue,

## 星数曲线

```mermaid
xychart-beta
    title "croutoncreations/redline 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-13", "2026-12-30"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-12-01 30 → 2026-12-30 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e9195ee44782` · [字段定义](../../DATASET.md)*
