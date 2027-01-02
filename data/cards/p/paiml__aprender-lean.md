# paiml/aprender-lean

⭐ 5 · Lean · MIT · 推送 2027-01-01 · [GitHub](https://github.com/paiml/aprender-lean) · [官网](https://paiml.github.io/aprender-lean/) · 组织维护

**面向 ML、数值内核与系统验证的 Lean 4 机器校验证明库**

一个可复用的 Lean 4（v4.38.0-rc2 固定版本）证明库，包含两个独立 Lake 子包：core 包零 Mathlib 依赖（43 个模块、355 个定理），math 包依赖 Mathlib 4.38 与选择性 cslib（10 个模块、61 个定理）。定理覆盖张量形状、量化布局（Q4_0/Q4_K/Q6_K/FP8）、注意力掩码、KV 缓存、投机解码、张量并行、MoE 路由等主题。通过 4 层验证门（构建扫描、100% 覆盖与公理固定、独立内核重放、文档机械校验）保证证明无 sorry 且可复现，并提供 make 命令运行验证与变异自测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个模块、416 个经内核校验的定理，core 包零 Mathlib 依赖
- 4 层验证门：零 sorry/admit、100% 定理覆盖审计、独立类型检查器重放
- README 数值与链接由 scripts/verify_readme.sh 机械校验
- 覆盖量化、FlashAttention 分块、投机解码、张量并行等 ML 主题的定理

## 适用场景

- 下游 Lake 项目将量化/KV 缓存/解码等不变量证明作为依赖引入
- 对 ML 数值内核和 GPU kernel 做形式化安全性质验证
- 参考 proof library 的分层组织与覆盖审计工作流构建自己的证明库

## 场景标签

 · 领域:形式化验证/定理证明

## 证据(README 行号)

> L12: Reusable, kernel-checked Lean 4 (`v4.38.0-rc2`) proof library for machine learning, numerical kernels, and systems 
> L22: |`«aprender-lean»`|lakefile.toml (`srcDir = "core"`)|`AprenderLeanCore`|None (pure Lean 4)|43|355|3|
> L127: |2. 100% Coverage & Axiom Pin|100% of theorems (416/416) audited in core/Axioms.lean & math/Axioms.lean against `[

## 星数曲线

```mermaid
xychart-beta
    title "paiml/aprender-lean 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2027-01-01 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4bf0a43ede9b` · [字段定义](../../DATASET.md)*
