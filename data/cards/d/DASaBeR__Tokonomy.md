# DASaBeR/Tokonomy

⭐ 5 · C# · MIT · 推送 2026-12-03 · [GitHub](https://github.com/DASaBeR/Tokonomy) · 个人维护

**给编码 agent 做强弱模型路由与成本核算的 .NET CLI**

开源 .NET CLI，运行在既有编码 agent 之上：强模型负责规划、评审与接管，廉价模型按单元写代码；每个单元由 build/lint/测试等确定性门禁判定接受与否，而非模型自报完成。所有调用记录进成本账本（.tokonomy/ledger.db），可按任务汇总成本。提供 solo/review/supervise 三种执行模式、中断续跑（--resume）、专用分支上的 Git 原生工作区，以及 tokonomy bench 多臂基准比较。当前处于 pre-alpha，基准证据规模尚小。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 强模型规划/评审/接管 + 廉价模型执行的架构师/工人路由
- build/lint/type/test 确定性门禁决定单元接受，运行于 docker/podman 容器或 Windows Sandbox
- 成本账本记录每次调用的 token 与费用，输出 tokonomy report
- tokonomy bench 支持 solo/review/supervise 及 direct/cheap-alone 基线臂对比

## 适用场景

- 让廉价模型承担常规编码、强模型只在关键节点介入以控制成本
- 要求每个代码变更通过构建与测试门禁后才被接受
- 比较不同执行模式在真实任务上的成本与成功率
- 在代理或受限网络环境下统一路由模型调用与 git/gate 命令

## 场景标签

`编码 Agent` `模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: Tokonomy — AI Coding-Agent Orchestration & Engineering Control
> L10: Think of building a house: an expensive architect draws the plan once, affordable builders do the bricklaying, and 
> L40: |**Architect / worker routing**|A strong model plans, reviews and rescues; a cheap model writes the bulk of the cod

## 星数曲线

```mermaid
xychart-beta
    title "DASaBeR/Tokonomy 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-03 3 → 2026-12-06 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `243378bfd4e8` · [字段定义](../../DATASET.md)*
