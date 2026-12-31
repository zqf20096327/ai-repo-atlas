# krukah/mccfr

⭐ 3 · Lean · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/krukah/mccfr) · 个人维护

**MCCFR 收敛于纳什均衡的 Lean 4 机器证明库**

以 Lean 4 + Mathlib 形式化证明 CFR 与 Monte Carlo CFR 在有限二人零和、完美 recall 博弈中按 O(1/√T) 速率收敛到纳什均衡。库内按域组织定理模块（Regret、Normal、Extensive、Horizon、Nesting、Subgame、CfrPlus/CfrLinear 等），对应 Zinkevich 2007、Lanctot 2009、Tammelin 2015 等论文结果，并声明假设（HeadsUp、Zerosum、Recalls、Bounded）。通过 lake 构建验证 axiom check；配套站点与 API 文档；可运行的 CFR 实现位于独立仓库 krukah/nlhe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主定理 Extensive.isNash_averageStrategy 与 Extensive.mean_exploit_le 的机器证明
- 覆盖 CFR+/Linear CFR/剪枝/结果采样/重要性采样等十余个变体的定理模块
- lake build 自带 linter 与 axiom check 验证流程

## 适用场景

- 为博弈论或算法收敛性教学查找形式化证明
- 在 Lean 4 中复用 MCCFR 收敛性定理做后续形式化
- 对照原论文核对各 CFR 变体的证明前提与结论

## 场景标签

 · 领域:形式化数学/机器学习理论

## 证据(README 行号)

> L3: A Lean 4 + Mathlib proof that CFR and Monte Carlo CFR converge to Nash equilibrium.
> L15: ## Theorems
> L51: Explore: krukah.com/no-regrets. API docs: krukah.com/mccfr/docs.

## 星数曲线

```mermaid
xychart-beta
    title "krukah/mccfr 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bece11fa6de4` · [字段定义](../../DATASET.md)*
