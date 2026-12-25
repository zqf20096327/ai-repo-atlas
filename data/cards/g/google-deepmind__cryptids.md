# google-deepmind/cryptids

⭐ 88 · Lean · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/google-deepmind/cryptids) · [官网](https://google-deepmind.github.io/cryptids/) · 组织维护

**形式化数学猜想检验与 Busy Beaver 图灵机的 Lean 4 证明库**

包含两个 Lean 4 形式化库：Cryptids/ 为 Goldbach、黎曼假设、ZF 一致性、Weak Collatz 等十余个数论与集合论猜想提供 Certified 状态归约与停机等价证明（Halts M ↔ 命题）；BusyBeaver/ 为 BB(6)、BB(3,3)、BB(2,5) 持留机提供内核验证的行为证明，部分归约来自自主 agentic 流程发现的论文结果。证明分零公理、构造性、经典三个公理层级在 CI 审计，无 sorry。面向数学形式化与可计算性研究者，通过 lake 构建验证。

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

- 十余个猜想的端到端停机等价证明（Halts M ↔ 猜想）
- Busy Beaver BB(6)/BB(3,3)/BB(2,5) 持留机的行为证明
- 证明按零公理/构造性/经典三层级在 CI 审计，无 sorry

## 适用场景

- 查阅特定数学猜想对应的小图灵机状态归约
- 在 Lean 4 中复现并验证停机等价证明
- 研究 Busy Beaver 持留机的已证明行为

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains two Lean 4 (`v4.35.0-rc4`) formalization libraries for small Turing machines whose halting 
> L5: 1. **Conjecture-Checking Turing Machines (`Cryptids/`)** — Certified state reductions (`goldbach_21`, `goldbach_19`,

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/cryptids 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 74 --> 89
    line [75, 76, 75, 76, 75, 76, 77, 79, 81, 83, 84, 86, 88, 88]
```

2026-11-26 75 → 2026-12-25 88（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2280690e8dfc` · [字段定义](../../DATASET.md)*
