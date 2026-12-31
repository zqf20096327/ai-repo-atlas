# wontopos/glasshouse

⭐ 17 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/wontopos/glasshouse) · 组织维护

**公开提交与核验 AI 记忆基准测试结果的仓库**

一个发布 AI 记忆基准结果的公开场所：以逐题记录为核心证据，任何人可据其复算汇总数字。仓库定义了 11 条治理规则，包括评测判分器与提示词由版本固定、提交需附带运行与 harness、公开投票决定版本演进等。Wontopos 承担托管角色并声明了利益冲突约束，全部内容为 Apache 2.0 许可。当前 v0.1 为草稿未发布，submissions 目录为空，companies 目录仅登记已有的公开声明数字且未经本仓库验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提交须附带逐题记录，供任何人复算汇总数字
- 判分器与提示词由基准版本固定，reader（答题模型）由提交者选择并标注
- 通过公开投票机制决定下一版本的规则变更
- 全部内容 Apache 2.0，可整体迁出独立运行

## 适用场景

- 提交 AI 记忆系统的基准测试结果供社区核验
- 查阅 LoCoMo/LongMemEval/BEAM 等基准上各家公开声明数字
- 参与基准规则与判分标准的公开讨论与投票

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A place to put memory benchmark results where anyone can check them.
> L16: 1. **Publish the per-question record.** Anyone can recompute the number from it. The
> L62:  glasshouse-v0.1/ the benchmark. One directory per version, kept.

## 星数曲线

```mermaid
xychart-beta
    title "wontopos/glasshouse 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fa50a27f98de` · [字段定义](../../DATASET.md)*
