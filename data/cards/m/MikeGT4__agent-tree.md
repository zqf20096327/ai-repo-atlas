# MikeGT4/agent-tree

⭐ 34 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/MikeGT4/agent-tree) · [官网](https://www.digitalroots.de/en/leistungen/software/agent-tree/) · 个人维护

**Claude Code 终端侧栏：实时树形查看并管理各终端中的 agents**

作为 Claude Code 插件运行的终端侧边栏，将一个会话中的 agents 以实时树形展示，并覆盖所有打开的终端。提供报告、文件、日志、成本与终端五个标签页，按 agent 显示 token 与费用。用户可停止或重定向子 agent、切换模型与 effort 等级、开关 advisor。可选功能：将简单任务交给本地模型（Ollama、LM Studio）以节省 token。每日从 raw.githubusercontent.com 检查新版本并自动执行 plugin update。需 Claude Code 2.1.292+。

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

- 跨所有打开终端的实时 agent 树视图
- 按 agent 统计 token 与成本的标签页
- 停止/重定向子 agent、切换模型与 effort
- 可选将简单任务交给本地模型（Ollama、LM Studio）

## 适用场景

- 同时运行多个 Claude Code 子 agent 时集中监控与干预
- 查看各 agent 的 token 消耗与费用
- 用本地模型处理简单任务以减少 API token 用量

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L3:  A side pane for Claude Code that shows a session's agents as a live tree.
> L21: Stop and correct running sub-agents, switch model and effort for them and the main session, toggle the advisor, cha

## 星数曲线

```mermaid
xychart-beta
    title "MikeGT4/agent-tree 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-20"]
    y-axis "stars" 23 --> 35
    line [24, 25, 27, 28, 29, 31, 33, 34, 34]
```

2026-11-25 24 → 2026-12-20 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9bcdf7410588` · [字段定义](../../DATASET.md)*
