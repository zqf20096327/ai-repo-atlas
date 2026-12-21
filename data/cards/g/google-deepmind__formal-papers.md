# google-deepmind/formal-papers

⭐ 1,674 · Lean · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/google-deepmind/formal-papers) · [官网](https://google-deepmind.github.io/formal-papers/) · 组织维护

**Lean 4 机器校验的数学与计算机论文形式化语料库与共享库**

由 PaperLib 共享库与按发表年份分片的 formal-papers-* 仓库组成的语料库：收录以 Lean 4 编写、经 Lean 内核校验（无 sorry）的数学与计算机科学论文形式化结果。PaperLib 提供可复用定义与定理，并以 megatheorem 机制（私有公理支撑的标注声明）处理上游库缺失的理论，证明后自动解除依赖。形式化由 AI 系统自主生成，README 明确声明可能存在定义或陈述错误，定位为实验性研究产物。安装需 git/curl/elan，构建用 Lake。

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

- Lean 4 内核机器校验的论文形式化语料，按年份分片为 40+ 个仓库
- PaperLib 共享库基于 Mathlib/TauCeti/cslib 构建，提供可复用定义与定理
- megatheorem 机制：以标注公理记录未证明的文献定理，证明后自动解除下游依赖
- 提供 lake exe axioms 工具审计公理依赖与重复声明，含搜索脚本与预构建缓存

## 适用场景

- 查找某篇 arXiv 论文是否已有 Lean 4 形式化并本地构建核验
- 为形式化论文补充背景理论时检索 PaperLib 中的可复用定义
- 向作者或维护者报告形式化与原文之间的差异

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Formal Papers** is an open collection of machine-checked mathematical and computer science formalizations in **Lea
> L11: The Lean formalizations, documentation, and per-paper notes in this project were generated autonomously by AI syste
> L71: This repository (`formal-papers`) is a single Lake package defining the shared PaperLib library (it does not contai

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/formal-papers 星数(近 14 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 20 --> 1824
    line [170, 828, 1296, 1477, 1529, 1560, 1594, 1615, 1632, 1641, 1659, 1667, 1670, 1674]
```

2026-12-06 170 → 2026-12-21 1,674（+1,504）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d91bc32a1899` · [字段定义](../../DATASET.md)*
