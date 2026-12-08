# csinva/weight-space-programming-autoresearch

⭐ 158 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/csinva/weight-space-programming-autoresearch) · [官网](https://arxiv.org/abs/2611.18114) · 组织维护

**用 LLM agent 手写权重构建可解释 transformer 与脑编码模型的论文代码**

iWSP（interpretable weight-space programming）的方法实现仓库：LLM agent 不经训练，直接以代码形式书写 transformer 的权重与特征，通过单一验证分数迭代保留最佳版本；应用于算法任务、NLP 分类以及狨猴电生理、人类 fMRI、ECoG 等神经科学编码模型。仓库包含实验代码、agent prompt 与完整运行日志，实验按 evolve/nl-bottleneck/evolve-neuro/vision/ecog 等目录组织，每次运行保存独立快照文件夹。运行需 uv 与 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 以代码直写权重、禁止训练，按验证分数迭代
- 覆盖算法任务、NLP 分类与多种脑编码模型实验
- 提供可读性重建测试：从 200 词描述重建模型
- 仓库含论文代码、agent prompt 与完整运行日志

## 适用场景

- 复现论文中的可解释 transformer 与脑编码实验
- 研究无训练、由 agent 手写权重的建模流程
- 为神经科学编码模型构建可解释特征

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L13:  Animated overview of interpretable weight-space programming (iWSP): an LLM agent writes an interpretable brain enc
> L19: **Interpretable weight-space programming (iWSP)** takes a different route: an LLM agent builds the model by writing
> L21: This repo holds the code, agent prompts and full logs behind the paper.

## 星数曲线

```mermaid
xychart-beta
    title "csinva/weight-space-programming-autoresearch 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 27 --> 164
    line [38, 42, 43, 48, 57, 61, 64, 67, 80, 92, 104, 113, 120, 127, 131, 137, 138, 141, 143, 145, 147, 151, 152, 153, 153]
```

2026-11-08 38 → 2026-12-08 153（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8e5c5f0b6910` · [字段定义](../../DATASET.md)*
