# gogoymh/git-ontology-agent

⭐ 43 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护

**用 git 分支+本体管理 agent 中途请求与合并的框架**

Python 3.9+、零依赖的 agent 请求编排工具：每条用户新请求开启一个 git 分支（req/<n>），工作状态记录为类型化 claim（Request/Constraint/Assumption/Finding/Decision/Progress）并维护 depends_on 依赖图；由决策模型判断新请求与进行中任务的关系（supplement/correction/independent/cancel/progress），只重做受依赖影响的步骤，合并时按 claim 类型规则处理冲突，并依据 claim status 区分已确认与进行中内容，生成中期与最终回答。提供终端 UI 与 MCP 支持，需连接模型使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每请求一个 git 分支，claim 级三路合并
- 依赖图决定仅重做受影响的步骤
- 决策模型判断请求关系，置信度低于阈值时向用户追问
- claim status 控制中期回答措辞，无效结果不陈述

## 适用场景

- agent 执行长任务时中途补充约束而不必重跑全部步骤
- 并行插入独立问题并各自合并结果
- 追溯最终回答中每部分来源请求

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L149: |4|Process|LLM + ontology|one claim commit per step, any working style (ReAct or other); only dependents of a chan
> L167: { "model": "typesafe/jev-1.14",

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 34 --> 44
    line [35, 36, 37, 38, 39, 40, 41, 42, 43]
```

2026-12-03 35 → 2027-01-01 43（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `6f9e48e5b15c` · [字段定义](../../DATASET.md)*
