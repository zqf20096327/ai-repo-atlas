# gogoymh/git-ontology-agent

⭐ 41 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护 · 中文 README

**用 git 分支与本体管理 agent 任务的中途请求与合并**

面向构建对话 agent 的开发者：把每个请求做成一个 git 分支（req/<n>），工作状态表示为带类型（Constraint/Assumption/Finding 等）的 claims，由决策模型判定新请求与进行中任务的关系（补充/纠正/独立/取消/进度），依赖图决定哪些 claim 需要重做，claim 级三分支合并按类型规则解决冲突，输出 interim 与 final 两级答案并保留溯源。Python 3.9+ 实现，零第三方依赖，提交仅用 git plumbing，阈值配置在 policy.yaml。README 未给出 LLM 推理外的硬件要求。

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

- 每请求一个 git 分支，claim 级三分支合并与类型化冲突规则
- 决策模型判定五种请求关系，置信度低于 0.8 时反问用户
- 依赖图驱动的最小重做：只有 dependent claims 被标记 invalid 并重算
- 按 claim status 生成 interim 答案，未定结果不作事实陈述

## 适用场景

- 多轮对话中用户中途追加约束，agent 只重算受影响的步骤
- 插入无关请求时并行开分支而不打断进行中的任务
- 需要追溯最终答案各部分来自哪个请求的场景

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L21: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L147: |2|Relation|decision model|supplement, correction, independent, cancel or progress (below)|
> L166: // what the agent sends the decision model (Typesafe Jev)

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-28"]
    y-axis "stars" 34 --> 42
    line [35, 36, 37, 38, 39, 40, 41, 41]
```

2026-11-29 35 → 2026-12-28 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `bf55856f4d67` · [字段定义](../../DATASET.md)*
