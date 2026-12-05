# simple-agent-lab/RSIHub

⭐ 397 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/simple-agent-lab/RSIHub) · 组织维护 · 中文 README

**面向 agent 自进化研究的可控实验框架：固定评估器+可溯源谱系**

RSIHub 是一个基于文件的 agent 进化实验框架：候选 agent 在冻结的评估器上运行，每次变异限定在声明过的可变路径内，全部生成记录（父提交、评估记录、工件）写入 archive.jsonl 与 Git 标签，保证可复现与可审计。进化循环由 select→rollout→analyze→mutate→guardrail→evaluate→absorb 七阶段组成，评估阶段由框架控制而非配方可选。内置 hill_climb、aevolve、ahe、gepa、hyperagents 五种配方，所有试验在 Harbor 执行器上运行。需要 Python 3.12+，面向 agent 构建者与研究人员，目前为活跃原型阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 七阶段进化循环，评估器冻结且框架所有，配方不可干预评分
- 可变路径声明 + guardrail 校验实际 diff 边界
- 证据写入 archive.jsonl 与 Git 标签，报告可重算
- 五种配方（hill_climb/aevolve/ahe/gepa/hyperagents）可组合

## 适用场景

- 在固定评估下比较不同 agent 进化策略
- 迭代改进 agent 的提示词、技能与 harness 代码
- 对自改进实验做可复现的谱系追溯与审计
- 以 Skill 为整体单元进化指令与校验脚本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L66: RSIHub gives an agent a controlled way to improve itself. It runs candidate
> L118: Evaluation is never a selectable operator — it stays framework-owned. See
> L122: An outer agent can choose the research action sequence through `evolve agent`.

## 星数曲线

```mermaid
xychart-beta
    title "simple-agent-lab/RSIHub 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 164 --> 418
    line [309, 185, 342, 357, 358, 362, 365, 367, 368, 373, 374, 376, 377, 379, 382, 386, 390, 391, 392, 396, 397, 397]
```

2026-11-02 309 → 2026-12-05 397（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `66fffde1cf94` · [字段定义](../../DATASET.md)*
