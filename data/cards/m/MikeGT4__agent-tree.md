# MikeGT4/agent-tree

⭐ 34 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/MikeGT4/agent-tree) · [官网](https://www.digitalroots.de/en/leistungen/software/agent-tree/) · 个人维护

**为 Claude Code 提供跨终端 agent 树状视图与管控的侧边栏插件**

Claude Code 的终端侧边栏插件：将当前会话及其子 agent 以实时树状图展示，并跨所有打开的终端汇总。提供报告、文件、日志、费用与终端五个标签页，显示每个 agent 的 token 与费用。支持停止/写入子 agent、切换主会话与新子 agent 的模型与 effort 等级、查看用量上限。可选将简单任务交由本地模型（Ollama、LM Studio）执行以节省 token。安装要求 Claude Code 2.1.292 以上版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时树状视图展示会话与子 agent，跨多个终端汇总
- 按 agent 显示 token 与费用，含报告/文件/日志/费用/终端标签页
- 可停止子 agent、切换模型与 effort、查看用量上限
- 可选把简单任务交给本地模型（Ollama、LM Studio）节省 token

## 适用场景

- 并行运行多个 Claude Code 子 agent 时统一监控与管控
- 追踪各 agent 的 token 消耗与费用
- 把简单子任务分流到本地模型降低成本

## 场景标签

`编码 Agent` `多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A side pane for Claude Code that shows a session's agents as a live tree.
> L24: Stop and correct running sub-agents, switch model and effort for them and the main session, toggle the advisor, cha
> L28: Optional: Claude Code hands simple tasks to your local model (Ollama, LM Studio) and saves tokens.

## 星数曲线

```mermaid
xychart-beta
    title "MikeGT4/agent-tree 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-22"]
    y-axis "stars" 23 --> 35
    line [24, 25, 27, 28, 29, 31, 33, 34, 34]
```

2026-11-25 24 → 2026-12-22 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ce7e543d64ff` · [字段定义](../../DATASET.md)*
