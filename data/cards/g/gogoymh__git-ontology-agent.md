# gogoymh/git-ontology-agent

⭐ 40 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护

**以 git 分支与本体管理 agent 任务的中断请求与合并**

一个 Python 编写的 agent 任务编排框架（Python 3.9+，零依赖，MIT 许可）：把每条用户请求开为 git 分支 `req/<n>`，工作状态以类型化 claim 存储；由决策模型判定新请求与进行中任务的关系（补充/更正/独立/取消/进度），仅重做受依赖影响的部分，并按类型规则做 claim 级三方合并。提供中间回答与最终回答两种输出，中间回答依据 claim 状态措辞，不把未定工作说成事实。提交仅用 git plumbing，避免影响工作树。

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

- 每条请求一个 git 分支，claim 级三方合并与类型规则冲突裁决
- 决策模型判定请求关系（k1–k5），置信度低于阈值时改为向用户追问
- 依赖图驱动的最小重做：仅受变更影响 claim 被重做
- 中间/最终两阶段回答，按 claim 状态决定措辞

## 适用场景

- agent 执行长任务时用户新增约束或更正，只重做受影响步骤
- 在不打断进行中任务的情况下并行处理无关请求
- 追溯最终答案中每部分来自哪条请求

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Why use Git and an ontology for an agent?**
> L21: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L149: |4|Process|LLM + ontology|one claim commit per step, any working style (ReAct or other); only dependents of a chan

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-23"]
    y-axis "stars" 22 --> 41
    line [23, 31, 34, 35, 36, 37, 38, 39, 40, 40]
```

2026-11-24 23 → 2026-12-23 40（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e28879b19d15` · [字段定义](../../DATASET.md)*
