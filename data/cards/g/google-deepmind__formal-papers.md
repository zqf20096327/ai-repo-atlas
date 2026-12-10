# google-deepmind/formal-papers

⭐ 1,477 · Lean · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/google-deepmind/formal-papers) · [官网](https://google-deepmind.github.io/formal-papers/) · 组织维护

**为数学与计算机科学研究者提供机器校验的论文形式化集合**

基于 Lean 4 的开放集合，收录机器校验的数学与计算机科学形式化，由共享库 PaperLib 支撑（含可复用定义、结构与定理）。形式化由 AI 自主生成，README 明确声明预期存在错误：定理陈述可能偏离原文，megatheorem 仅作未证明声明、依赖私有公理并通过 `lake exe axioms` 追踪。仓库按发表年份分片存放各论文的独立 Lake 包，提供稀疏检出构建单篇论文、搜索 PaperLib 与贡献流程。所有内容标注为实验性研究产物，仅收录宽松许可的作品。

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

- Lean 4 内核机器校验的形式化论文集合，按发表年份分片组织
- 共享库 PaperLib 提供 megatheorem 机制并以公理追踪依赖
- 提供稀疏检出单篇论文、预构建缓存下载与搜索脚本
- 形式化与文档由 AI 生成，README 列明错误类型与核实要求

## 适用场景

- 查找某篇 arXiv 论文已有的 Lean 4 形式化版本
- 复用 PaperLib 中的定义与定理开展自己的形式化
- 检索某定理依赖了哪些未证明的 megatheorem 公理

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Formal Papers** is an open collection of machine-checked mathematical and computer science formalizations in **Lea
> L5: Formalizing a research paper often requires developing background theory not yet available in Mathlib or other share
> L11: The Lean formalizations, documentation, and per-paper notes in this project were generated autonomously by AI syste

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/formal-papers 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 40 --> 1607
    line [170, 828, 1296, 1477]
```

2026-12-06 170 → 2026-12-10 1,477（+1,307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `40740dd229c2` · [字段定义](../../DATASET.md)*
