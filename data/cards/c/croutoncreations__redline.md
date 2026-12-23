# croutoncreations/redline

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/croutoncreations/redline) · [官网](https://croutonhq.com/redline) · 组织维护

**排队调度 agent 任务，在订阅配额过期前用 Codex/Claude Code 跑完**

用 Go 编写的本地调度器（macOS 菜单栏应用 + 无头服务 + CLI + 仪表盘），监视 Codex 与 Claude 订阅的 5 小时/每周配额窗口，把排队任务（测试补齐、重构、依赖升级等）在剩余配额充足或临近重置时派发给所选编码 agent CLI。机制包括预留配额（reserve）、RUN/WAIT/UNKNOWN 决策记录、firesale 加速与过期 API 额度消耗；任务在 Git worktree 或 DevX 会话中隔离运行，默认自动派发关闭。仅本地运行：loopback 服务 + SQLite，无云端与遥测。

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

- 监视 5 小时/每周配额窗口，按 pace gap 策略决定 RUN/WAIT/UNKNOWN 并记录理由
- 支持 Codex CLI、Claude Code、Pi、Hermes 或任意命令作为执行 harness
- 内置 MCP server，agent 可查询配额、检查队列、添加任务
- 预留配额、tier 解锁、过期 API 额度消耗与 opt-in redemption 机制

## 适用场景

- 订阅配额临近重置时自动跑积压的重构和依赖升级任务
- 无人值守夜间在 Linux 服务器上派发排队任务
- 订阅附赠的月度 API 额度过期前消耗掉
- 让 Claude Code 通过 MCP 查询调度器为何在等待

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L43: - **Works with your agents.** Codex CLI, Claude Code, Pi, Hermes, or any command. Redline does
> L44:  not replace your harness; it decides when to launch it.
> L186: Redline ships an MCP server so Codex, Claude Code, or Pi can check allowance, inspect the queue,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4fe32c6d2687` · [字段定义](../../DATASET.md)*
