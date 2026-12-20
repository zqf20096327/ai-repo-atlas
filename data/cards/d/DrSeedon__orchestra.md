# DrSeedon/orchestra

⭐ 23 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/DrSeedon/orchestra) · 个人维护

**本地运行编码 agent 团队的编排平台：按公司方式管理多 agent**

基于 FastAPI + SQLite 的自托管编排平台，用户以 Web 仪表盘（可选 Telegram 桥接）管理一支编码 agent 团队：每个 worker 在独立 Git worktree 中持久会话，任务可跨重启与休眠恢复；内置任务管理器、worker 间消息协调、合并前的映射测试与变更测试变异检查、shell 执行前窄策略守卫。运行时支持 Claude Code、Codex、Grok 及内置 Harness，依赖用户自身的订阅或 API 额度。跨模型审查当前被策略冻结，非通用沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 worker 独立 Git worktree 隔离，合并前强制测试与变异检查
- 持久 agent 会话：可跨休眠与平台重启恢复，Claude/Codex 会话可休眠进程树
- 支持 Claude Code、Codex、Grok 与内置 Harness 多后端，按角色配置运行时
- Web 仪表盘实时查看聊天、任务清单、配额与项目控制

## 适用场景

- 在自己机器上编排多个编码 agent 并行处理项目任务
- 任务从指派到生成已测 diff 全程可控，人工决定合并
- 通过 Telegram 远程查看和推进 agent 团队工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Run a team of coding agents on your own machine. Each worker changes a separate Git worktree. Follow a task from ass
> L58: Each worker is a persistent agent session in its own worktree. Available runtimes include Claude Code, Codex, Grok,
> L159: Dashboard ◄──────► FastAPI service ◄──────► Session manager

## 星数曲线

```mermaid
xychart-beta
    title "DrSeedon/orchestra 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-20"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-21 22 → 2026-12-20 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9024547a72e8` · [字段定义](../../DATASET.md)*
