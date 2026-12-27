# croutoncreations/redline

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/croutoncreations/redline) · [官网](https://croutonhq.com/redline) · 个人维护

**监视订阅配额、调度 agent 任务的 macOS/CLI 工具**

面向使用 Codex 或 Claude 订阅的开发者：监视 5 小时与每周配额窗口，在配额将闲置或临近重置时，按策略（RUN/WAIT/UNKNOWN 且附决策理由）调度队列中的编码 agent 任务（测试补齐、重构、依赖升级、文档整理）。任务在 Git worktree 或 DevX 会话中隔离执行，保留结果、产物与日志；提供预留配额保护、firesale 加速、API 过期额度消费等机制。以菜单栏应用（macOS 13+）或 CLI/headless 服务（macOS/Linux/Windows）分发，本地运行、无云依赖，并内置 MCP server 供 agent 查询与操作队列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监视 5 小时/每周配额并在决策时给出 RUN/WAIT/UNKNOWN 理由
- 预留配额（reserve）保护交互使用，陈旧遥测默认等待
- 任务在 Git worktree/DevX 会话隔离运行，保留结果与日志
- 内置 MCP server，支持 Claude Code 插件与本地 Claude Code plugin

## 适用场景

- 把积压的重构/依赖升级任务在配额空闲时段自动执行
- 在配额重置前消耗即将作废的额度（含订阅附带的 API credit）
- 在 Linux 服务器上以 headless 服务夜间调度任务
- 通过 MCP 让对话中的 agent 查询配额与队列状态

## 场景标签

 · 领域:开发者工具/agent 任务调度

## 证据(README 行号)

> L5: Redline watches your Codex and Claude allowances and dispatches queued agent jobs when there's
> L43: - **Works with your agents.** Codex CLI, Claude Code, Pi, Hermes, or any command. Redline does
> L195: Redline ships an MCP server so Codex, Claude Code, or Pi can check allowance, inspect the queue,

## 星数曲线

```mermaid
xychart-beta
    title "croutoncreations/redline 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-13", "2026-12-27"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-28 30 → 2026-12-27 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fb779d9435b3` · [字段定义](../../DATASET.md)*
