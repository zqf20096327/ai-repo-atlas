# gogoymh/git-ontology-agent

⭐ 40 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护 · 中文 README

**用 git 分支与本体内存管理 agent 中途插话请求的框架**

一个 Python 编写的 agent 会话运行框架（Python 3.9+，零依赖）：把每条用户请求开成 git 分支 req/<n>，用 typed claims（state.yaml）记录工作状态，由决策模型判定新消息与进行中任务的关系（supplement/correction/independent/cancel/progress），只重做受依赖影响的步骤，按 claim 类型的规则做三方合并，并区分 interim 与 final 回答、标注每个结果的来源请求。提交用 git plumbing 完成，阈值存于 policy.yaml。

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

- 每条请求一个 git 分支，claim 级三方合并与类型规则消解冲突
- 依赖图驱动的最小重做：只重开受变更影响的 claim
- interim/final 双阶段回答，按 claim status 选择措辞
- 决策模型输出中立键（k1-k5），置信度低于阈值时改为追问

## 适用场景

- 任务进行中插入补充约束或纠正而不重跑全部步骤
- 并行处理不相关请求并分别追踪结果来源
- 需要审计每个 agent 结果出自哪条请求的场景

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L149: |4|Process|LLM + ontology|one claim commit per step, any working style (ReAct or other); only dependents of a chan

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 43
    line [3, 23, 31, 34, 35, 36, 37, 38, 39, 40, 40]
```

2026-11-22 3 → 2026-12-21 40（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d24910a38a35` · [字段定义](../../DATASET.md)*
