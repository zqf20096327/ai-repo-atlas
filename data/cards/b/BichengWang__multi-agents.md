# BichengWang/multi-agents

⭐ 198 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/BichengWang/multi-agents) · [官网](https://bichengwang.github.io/multi-agents/) · 个人维护

**让编码 agent 团队在隔离 worktree 中协作并对比单人成本的工具**

以 Python CLI（PyPI 包 multi-agent，命令 multi-agents）形式发布，在用户的仓库上运行编码 agent 团队：支持 solo、coder⇄reviewer、多 worker 加 judge、planner 分解任务四种拓扑；worker 复用已有的 Claude Code/Codex CLI 登录或经 OpenAI Agents SDK 接任意模型，每个 worker 在独立 git worktree 中工作，输出补丁与逐次调用的 token/成本/耗时记录。附带基准测试，在训练截止后新建的 GitHub issue 上将团队与单人 agent 做配对对比，报告解决率、置信区间与每任务成本；支持 --max-cost 预算与沙箱权限控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种团队拓扑（solo/review/best/plan）在隔离 git worktree 中运行
- 复用已有 Claude Code/Codex CLI 登录，无需 API key
- 逐次 agent 调用的 token、成本、秒数明细记录与 --max-cost 预算
- 基于训练截止后任务的团队 vs 单人配对基准（McNemar 检验、置信区间）

## 适用场景

- 在同一任务上量化多 agent 团队相比单人 agent 的收益与成本
- 让多个编码 CLI 并行产出补丁并由 judge 选优
- 从 GitHub issue 直达 draft PR 的工作流
- 作为 Claude Code/Codex 的插件由运行中的 agent 调用团队任务

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: multi-agents architecture: entry points feed a team runner (solo, review, best, plan topologies; Claude Code, Codex
> L24: loop, or several agents with a judge. Workers are the coding CLIs you already use (Claude Code,
> L155: The benchmark runs team specs against solo agents on GitHub issues opened after the models'

## 星数曲线

```mermaid
xychart-beta
    title "BichengWang/multi-agents 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-28", "2026-12-06", "2026-12-07"]
    y-axis "stars" 111 --> 210
    line [119, 158, 162, 193, 199, 200, 201, 202, 198, 198]
```

2026-11-07 119 → 2026-12-07 198（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fa228e8adf17` · [字段定义](../../DATASET.md)*
