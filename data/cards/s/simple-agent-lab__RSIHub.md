# simple-agent-lab/RSIHub

⭐ 424 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/simple-agent-lab/RSIHub) · 组织维护 · 中文 README

**面向研究者的 agent 自进化实验框架，冻结评测器并记录可验证谱系**

基于文件的 agent 自我改进框架：按 select→rollout→analyze→mutate→guardrail→evaluate→absorb 的七阶段循环运行候选 agent，评测器保持冻结且不可被候选改动，每个 recipe 声明可变更路径（mutable surface），所有生成过程写入带 Git 谱系与 archive.jsonl 记录的存档以便复现与审计。试验通过 Harbor 执行器在容器中运行并捕获轨迹；提供 hill_climb、aevolve、ahe、gepa、hyperagents 五种 recipe。面向 agent 构建者与研究者，需要 Python 3.12+。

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

- 评测器冻结 + 声明式变异边界（guardrail 框架强制）
- 每次进化写入 archive.jsonl 与 Git tag，结果可重算审计
- 9 个命名 stage 的 operator 插件体系，recipe 无代码组合
- evolve view 本地只读查看实验健康度、进度与完整轨迹

## 适用场景

- 在固定评测基准下对比不同 agent 进化策略
- 迭代改进系统提示词、任务技能或 agent harness 代码
- 需要留档每代变更原因与谱系的可复现实验

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L67: RSIHub gives an agent a controlled way to improve itself. It runs candidate
> L90: may be edited, and which evaluations admit a new generation. The framework owns
> L119: Evaluation is never a selectable operator — it stays framework-owned. See

## 星数曲线

```mermaid
xychart-beta
    title "simple-agent-lab/RSIHub 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 383 --> 426
    line [386, 390, 391, 392, 396, 397, 398, 400, 403, 407, 408, 409, 412, 414, 417, 419, 420, 421, 423, 423]
```

2026-11-27 386 → 2026-12-26 423（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bb3649b9ab16` · [字段定义](../../DATASET.md)*
