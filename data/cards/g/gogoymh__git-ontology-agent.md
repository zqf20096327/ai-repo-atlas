# gogoymh/git-ontology-agent

⭐ 39 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护 · 中文 README

**用 git 分支与本体管理 agent 任务中插话的请求**

一个 Python 实现的 agent 运行机制库：把每条用户请求开成 git 分支（req/<n>），用类型化 claim 记录工作状态（Assumption/Constraint/Decision 等），由决策模型判定新请求与进行中任务的关系（补充/纠正/独立/取消/进度），据此只重做受依赖影响的步骤，并按类型规则做 claim 级三方合并。提供中期回答与最终回答两种输出，中期回答按 claim 状态决定措辞。Python 3.9+、零依赖、MIT 许可；另支持 MCP，提交仅用 git plumbing 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每请求一个 git 分支，claim 级三方合并与按类型合并规则
- 决策模型判定五种请求关系（supplement/correction/independent/cancel/progress），置信度低于阈值时向用户追问
- 依赖图决定只重做受影响的 claim，其余保留
- 中期回答按 claim status 措辞，不将未定工作当作事实陈述

## 适用场景

- 对话中途给 agent 补充约束而不重跑整个任务
- 纠正错误前提时自动作废依赖该前提的结果
- 并发处理与当前任务无关的请求并合并结果
- 追溯最终答案中每条结论来自哪条请求

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: Git Ontology Agent: every request is a branch, every answer is a merge.
> L21: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L149: |4|Process|LLM + ontology|one claim commit per step, any working style (ReAct or other); only dependents of a chan

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19"]
    y-axis "stars" 0 --> 42
    line [3, 23, 31, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-22 3 → 2026-12-19 39（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e371a9f680e7` · [字段定义](../../DATASET.md)*
