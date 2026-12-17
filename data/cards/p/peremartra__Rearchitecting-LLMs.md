# peremartra/Rearchitecting-LLMs

⭐ 85 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/peremartra/Rearchitecting-LLMs) · [官网](https://hubs.la/Q040tvsK0) · 个人维护

**LLM 结构化优化书籍官方代码：让 AI 工程师学习剪枝蒸馏**

Manning 图书《Rearchitecting LLMs》的官方笔记本仓库，提供将大型预训练模型转化为高效小型模型（SLM）的结构化技术实践：深度/宽度剪枝、知识蒸馏、LoRA/DoRA 微调与量化、注意力优化、MoE 动态路由及偏差感知的 Fair Pruning。13 章配套 hands-on lab，多数笔记本可在免费 Colab T4 上运行，其余在章节 README 标注所需 GPU；另提供 NotebookLM 伴随空间与基于 GitHub Discussions 的课程/读书会实验流程。内容为书籍的教学代码，最佳体验需配合原书。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 章笔记本覆盖剪枝、蒸馏、微调、量化、注意力优化与 MoE
- 多数实验可在免费 Colab T4 运行，需要更强 GPU 的章节有标注
- 支持 Apple Silicon（MPS）本地运行，含 M1/M2 训练问题的规避方案
- 提供 NotebookLM 对话式伴随空间与课程教学 fork 工作流

## 适用场景

- 系统学习把大模型剪枝蒸馏成领域专用小模型
- 在课程或读书会中组织 hands-on 优化实验
- 在免费 Colab 或 Mac 上复现模型优化流程

## 场景标签

`教程课程` `微调` `模型量化` · 领域:学习与行业

## 证据(README 行号)

> L16: *This is the official repository for the book [Rearchitecting LLMs - Structural techniques for efficient models](
> L21: The book teaches **optimization techniques** for transforming large pre-trained models into efficient Small Languag
> L23: Beyond these foundational techniques, the book introduces **original methodologies** like Fair Pruning (bias-aware 

## 星数曲线

```mermaid
xychart-beta
    title "peremartra/Rearchitecting-LLMs 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 79 --> 86
    line [80, 81, 80, 81, 82, 83, 84, 85, 85]
```

2026-11-18 80 → 2026-12-17 85（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `fdbd97276551` · [字段定义](../../DATASET.md)*
