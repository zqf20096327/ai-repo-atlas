# google-deepmind/formal-papers

⭐ 1,296 · Lean · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/google-deepmind/formal-papers) · 组织维护

**面向数学与计算机科学研究者的 Lean 4 论文形式化集合与共享库**

由 DeepMind 维护的开源集合：将数学与计算机科学论文形式化为经 Lean 4 内核机器检验的证明，按发表年份分库（formal-papers-1500 至 2026），共享定义与定理收录在 PaperLib 库中，后者构建于 Mathlib、TauCeti、cslib 之上。AI 生成的形式化通过 megatheorem 标签与私有公理记录未证明声明，依赖关系可用 lake exe axioms 审计。README 明确说明内容为 AI 自主生成、属实验性研究产物，可能存在错误，需自行核验。仅收录宽松许可的原始论文。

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

- Lean 4 内核机器检验的形式化证明（无 sorry）
- PaperLib 共享库，含 megatheorem 公理依赖追踪机制
- 按论文发表年份分片的 40 余个下游仓库
- 提供 PaperLib 搜索脚本与预构建缓存获取工具

## 适用场景

- 查找某篇 arXiv 论文对应的机器检验形式化
- 基于 PaperLib 复用共享定义开展新的形式化
- 审计某论文证明依赖了哪些未证明的 megatheorem 公理

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # Formal Papers & PaperLib
> L3: **Formal Papers** is an open collection of machine-checked mathematical and computer science formalizations in **Lea
> L11: The Lean formalizations, documentation, and per-paper notes in this project were generated autonomously by AI syste

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/formal-papers 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 105 --> 893
    line [170, 828, 828]
```

2026-12-06 170 → 2026-12-08 828（+658）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f2ee58e4497d` · [字段定义](../../DATASET.md)*
