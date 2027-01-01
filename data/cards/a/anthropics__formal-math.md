# anthropics/formal-math

⭐ 2,624 · Lean · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/anthropics/formal-math) · 组织维护

**Anthropic 发布的 Lean 4 机器验证形式化数学证明集合**

Anthropic 以仓库形式发布的 Lean 4 形式化项目集合，每个子目录是独立的 Lake 项目，含工具链锁定与构建说明。项目遵循 Palomar 提交模板（Challenge.lean/Solution.lean/comparator.json），覆盖黎曼 zeta 函数零点、3SUM/APSP 下界、ETH 反例、VP≠VNP、格密码与不变子空间问题等定理。CI 按变更的项目目录增量验证，通过标准为 lake build 无 sorry 且经 Palomar 注册表的 comparator、nanoda 独立内核与 landrun 沙箱验收。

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

- 6 个独立 Lean 4 形式化项目，各带工具链锁定与构建说明
- CI 按目录增量验证，含 nanoda 独立内核与 landrun 沙箱的验收检查
- 遵循 Palomar 提交模板， comparator 配置声明于 comparator.json

## 适用场景

- 查阅特定数学定理的机器验证 Lean 4 证明
- 按相同模板向 Palomar 提交自己的形式化项目
- 在本地用 comparator-check.sh 验证项目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Machine-checked Lean 4 formalizations published by Anthropic. Each subdirectory is a self-contained Lake project wit
> L7: |`zeta23/`|More than two thirds of the zeros of the Riemann zeta function are simple and on the critical line (Alpög

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/formal-math 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1222 --> 2751
    line [1349, 1617, 1781, 1906, 2019, 2115, 2248, 2398, 2417, 2426, 2444, 2478, 2502, 2517, 2537, 2544, 2546, 2561, 2571, 2577, 2586, 2594, 2598, 2601, 2608, 2620, 2624]
```

2026-12-02 1,349 → 2027-01-01 2,624（+1,275）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a9f224836940` · [字段定义](../../DATASET.md)*
