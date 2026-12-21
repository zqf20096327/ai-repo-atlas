# gogoymh/git-ontology-agent

⭐ 40 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护

**面向 agent 开发者的任务管理库：每请求一分支，本体决定重做与合并**

以 git 分支承载 agent 的多请求并发工作流：每个请求对应 req/<n> 分支，工作状态以带类型与依赖关系的 claims（yaml）记录；决策模型判定新请求与进行中任务的关系（supplement/correction/independent/cancel/progress），本体按类型规则做 claim 级三方合并并只重做受依赖影响的步骤。LLM 依据 claim 状态措辞生成中间与最终答案，保证未定事项不被表述为事实。Python 3.9+，零依赖，MIT 许可。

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

- 每请求一个 git 分支，commit 仅用 git plumbing 完成（无 checkout/工作树）
- typed claims + depends_on 依赖图决定只重做受影响的步骤
- 按 claim 类型规则（Constraint 叠加/Assumption 后者胜等）做 claim 级合并
- 支持中间答案（branch 视角）与最终答案（merge 视角）两种输出

## 适用场景

- agent 任务执行中用户追加预算/修正约束，只重算受影响步骤
- 独立问题与进行中任务并行处理、互不干扰
- 需要追溯每个结果来自哪个请求的溯源场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L49: |Relation|How a new request relates to the one in progress, judged by a decision model: supplement, correction, ind
> L147: |2|Relation|decision model|supplement, correction, independent, cancel or progress (below)|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2b2965021c6a` · [字段定义](../../DATASET.md)*
