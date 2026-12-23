# lucidrains/populora

⭐ 20 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/lucidrains/populora) · 个人维护

**在共享基模型上演化 LoRA 种群的进化训练库**

PopuLoRA 论文的 Python 实现（标注 wip）：在共享基模型上维护 LoRA adapter 种群，经选择、交叉、变异进行进化，并将最优个体合并回基模型。支持按 LoRA 目标层配置变异/交叉参数、fitness sharing 小生境维持多样性、torchrun 多卡分布式进化、对接 gymnasium/dm_control 等环境的策略进化循环、Baldwin 式测试时训练、克隆选择超突变，以及多个种群间的协同进化与批量自回归生成。以 pip 包形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 选择-交叉-变异一步进化 LoRA 种群并支持按层配置算子参数
- fitness sharing 小生境机制防止拥挤盆地挤出稀有个体
- torchrun 多卡分布式评估与 checkpoint 断点续训
- coevolve 框架支持 proposer/solver 等多种群协同进化

## 适用场景

- 对语言模型 LoRA adapter 做种群式进化搜索训练
- 在 gymnasium/dm_control 等环境中进化策略网络
- 研究测试时训练与协同进化机制

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Implementation of PopuLoRA: Co-Evolving LLM Populations for Reasoning Self-Play (Roger Castanyer et al., vmax.ai). M
> L20: `pop.evolve_(fitnesses)` runs selection, parent selection, crossover, and mutation in one step. Batch evaluation al

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/populora 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-24 20 → 2026-12-23 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `963aa6ccdf3d` · [字段定义](../../DATASET.md)*
