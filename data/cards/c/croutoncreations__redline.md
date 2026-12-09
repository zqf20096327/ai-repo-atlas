# croutoncreations/redline

⭐ 32 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/croutoncreations/redline) · [官网](https://croutonhq.com/redline) · 组织维护

**为订阅用户排队调度 agent 任务，用完将过期的配额**

Redline 是一个 macOS 菜单栏应用与 CLI/headless 服务，监控 Codex 与 Claude 订阅的 5 小时/每周配额窗口，在配额将被浪费时按策略（RUN/WAIT/UNKNOWN，附决策说明）分派排队的编码任务到 Codex CLI、Claude Code、Pi、Hermes 或任意命令行 harness。任务在 Git worktree 或 DevX 会话中隔离运行，保留结果、产物与日志。数据仅存本地 loopback 服务与 SQLite 文件，需用户已有的 CLI 登录；自动分派默认关闭，可配置保留配额。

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

- 监控 5 小时与每周配额窗口，每轮决策记录 RUN/WAIT/UNKNOWN 及原因
- 支持 Codex CLI、Claude Code、Pi、Hermes 或任意命令作为 harness
- 任务在 Git worktree/DevX 会话隔离运行，保留结果、产物与日志
- 内置 MCP server，agent 可查询配额、查看与添加任务

## 适用场景

- 在配额重置前把积压的测试补充、重构、依赖升级跑完
- 过期前用完订阅赠送的 API credit
- 夜间无人值守地在 Linux 机器上分派编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Redline watches your Codex and Claude allowances and dispatches queued agent jobs when there's
> L43: - **Works with your agents.** Codex CLI, Claude Code, Pi, Hermes, or any command. Redline does
> L47: - **Local only.** A loopback service, a SQLite file, and your existing CLI logins. No cloud, no

## 星数曲线

```mermaid
xychart-beta
    title "croutoncreations/redline 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-05", "2026-12-09"]
    y-axis "stars" 14 --> 33
    line [15, 23, 24, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-12 15 → 2026-12-09 32（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b6364038bdb3` · [字段定义](../../DATASET.md)*
