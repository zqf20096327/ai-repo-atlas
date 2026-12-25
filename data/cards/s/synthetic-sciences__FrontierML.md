# synthetic-sciences/FrontierML

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/synthetic-sciences/FrontierML) · [官网](https://frontierml.ai/) · 组织维护

**评估 AI agent 自主开展 ML 研究的 15 个开放式基准任务集**

Synthetic Sciences 发布的 25 个开放式 ML 研究问题中的 15 个，以 Harbor 任务形式开源。每个任务给 agent 十二小时、一台固定规格的 H100 机器、冻结的论文库与数据集，以及少量 API 模型额度；agent 无可查询的评分函数，提交模型/方法后由 agent 不可见的验证器面板给出 0–1 分。另以 Verifiers 环境发布在 Prime Intellect Environments Hub；其余 10 个任务私有保留，完整评测需联系官方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个开放式 ML 研究任务，以 stock Harbor 任务形式发布，预构建研究镜像与验证镜像
- 任务不提供可查询的分数，agent 自行决定测量证据；验证器在 agent 不可见面板上评分
- 同一批任务也发布为 Prime Intellect Environments Hub 上的 Verifiers 环境
- 提供 metric.py 汇总各 harness/模型的 0–1 平均分与任务级对比

## 适用场景

- 在固定算力的标准环境下评测自己的 agent 能否自主完成 ML 研究任务
- 对比不同 harness 与模型组合在开放研究问题上的表现
- 复现论文场景之外的成本可控的基准运行

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Evaluating AI agents at autonomous empirical ML R&D.** Read the report ·
> L24: easily: each is a stock Harbor task with fixed compute, two prebuilt images (one to research in, one to grade with)
> L56: Any harness runs a task, on any Harbor environment with H100s: a Harbor

## 星数曲线

```mermaid
xychart-beta
    title "synthetic-sciences/FrontierML 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `cead5145dd35` · [字段定义](../../DATASET.md)*
