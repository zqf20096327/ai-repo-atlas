# simple-agent-lab/RSIHub

⭐ 400 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/simple-agent-lab/RSIHub) · 组织维护 · 中文 README

**面向 agent 研究者的自改进进化框架：冻结评测器、可验证谱系**

以文件为载体的 agent 进化框架：候选 agent 在冻结评测器下运行，记录每次代际的变更原因与父提交、评测记录、工件等谱系，经 guardrail 校验可变边界后吸收改进。核心机制为七阶段进化循环（select→rollout→analyze→mutate→guardrail→evaluate→absorb），stage/operator/recipe 组合模型，内置 hill_climb、aevolve、ahe、gepa、hyperagents 五种配方，试验通过 Harbor 提供容器执行与轨迹捕获。提供 evolve view 只读查看器与 evolve agent 外部 agent 控制。要求 Python 3.12+，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结评测器与可变边界声明，评测不可被候选 agent 修改
- 七阶段进化循环与 stage/operator/recipe 组合模型
- archive.jsonl 与 Git 代际标签记录可复算的进化谱系
- 内置五种进化配方并附 Terminal-Bench 2 / Tau³ Banking 基准结果

## 适用场景

- 研究者在固定评测下比较不同 agent 进化策略
- 改进 agent 的提示词、技能包与 harness 实现
- 审查 agent 自改进实验的谱系与可复现性

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L66: RSIHub gives an agent a controlled way to improve itself. It runs candidate
> L71: - **For agent builders:** Improve prompts, skills, harnesses, and agent code in
> L73: - **For researchers:** Compare evolution strategies under fixed evaluation and

## 星数曲线

```mermaid
xychart-beta
    title "simple-agent-lab/RSIHub 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 164 --> 421
    line [185, 342, 357, 358, 362, 365, 367, 368, 373, 374, 376, 377, 379, 382, 386, 390, 391, 392, 396, 397, 398, 400]
```

2026-11-07 185 → 2026-12-07 400（+215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9200f3cf58e0` · [字段定义](../../DATASET.md)*
