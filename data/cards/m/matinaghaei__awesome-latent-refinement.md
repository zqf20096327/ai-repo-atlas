# matinaghaei/awesome-latent-refinement

⭐ 49 · CC0-1.0 · 推送 2026-12-26 · [GitHub](https://github.com/matinaghaei/awesome-latent-refinement) · 个人维护

**潜空间迭代推理与规划研究论文策展清单**

该仓库按模型与 agent 类型组织潜空间迭代计算相关研究文献：收录通过反复更新隐状态求解任务的推理模型（含 dedicated reasoners、looped language models 等分类），以及使用迭代潜计算决策的交互 agent（vision-language-action 模型、model-free planning）。条目按年份倒序排列，并附 arXiv 链接与代码、checkpoint、HuggingFace 模型等工件链接。仓库明确列出排除标准，如纯文本自细化、无迭代计算的标准前馈 transformer 等不收录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 dedicated reasoners / looped language models / VLA / model-free planning 分类组织文献
- 条目按年份倒序排列并附论文与代码链接
- 明确列出收录排除标准（排除纯文本自细化等方法）

## 适用场景

- 查找潜空间推理（latent reasoning）方向的论文与开源实现
- 调研 test-time compute / recurrent-depth 相关研究进展
- 了解 looped transformer 架构研究的整体脉络

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L21: （目录 12 行略）
> L29: The repository organizes this work by the kinds of models and agents it studies and links to code, checkpoints, and
> L31: ## 🧬 Reasoning Models

## 星数曲线

```mermaid
xychart-beta
    title "matinaghaei/awesome-latent-refinement 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 52
    line [12, 18, 26, 27, 31, 33, 36, 37, 43, 44, 46, 49, 49]
```

2026-11-28 12 → 2026-12-27 49（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `22cc1c0fab11` · [字段定义](../../DATASET.md)*
