# google-deepmind/formal-papers

⭐ 1,740 · Lean · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/google-deepmind/formal-papers) · [官网](https://google-deepmind.github.io/formal-papers/) · 组织维护

**AI 生成的 Lean 4 数学/计算机科学论文形式化集合与共享库**

由 Lean 4 机器验证的形式化论文集合，配套共享库 PaperLib（构建于 Mathlib 与 TauCati 之上，提供可复用定义与定理）。未在 Mathlib 覆盖的知名定理以 megatheorem 形式声明，通过私有 Lean 公理支撑，公理依赖记录在 formalization.yaml 中可审计。形式化由 AI 系统自主生成，README 明确提示可能存在定义或陈述错误。论文按出版年份分仓库存放，本仓库只含 PaperLib 与校验脚本。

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

- Lean 4 内核机器验证（无 sorry），megatheorem 公理依赖可通过 lake exe axioms 审计
- AI 自主生成形式化并附 per-paper notes 记录翻译问题
- 按出版年代分仓库收录（1500s 至 2027）
- 仅收录宽松许可（CC BY/CC0/MIT 等）的原作

## 适用场景

- 查阅某篇论文对应的形式化陈述与公理依赖
- 复用 PaperLib 中的共享 Lean 定义与定理
- 跟进 megatheorem 被证明后自动解除依赖的机制

## 场景标签

 · 领域:形式化验证/数学

## 证据(README 行号)

> L3: **Formal Papers** is an open collection of machine-checked mathematical and computer science formalizations in **Lea
> L11: The Lean formalizations, documentation, and per-paper notes in this project were generated autonomously by AI syste

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/formal-papers 星数(近 24 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 1897
    line [170, 828, 1296, 1477, 1529, 1560, 1594, 1615, 1632, 1641, 1659, 1667, 1670, 1674, 1680, 1690, 1698, 1701, 1707, 1710, 1723, 1736, 1740, 1740]
```

2026-12-06 170 → 2027-01-02 1,740（+1,570）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d9c56e5344ff` · [字段定义](../../DATASET.md)*
