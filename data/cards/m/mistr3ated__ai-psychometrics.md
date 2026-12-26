# mistr3ated/ai-psychometrics

⭐ 24 · HTML · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mistr3ated/ai-psychometrics) · [官网](https://psychometrics.ai) · 个人维护

**心理测量学 AI 在线书籍的配套代码库**

心理学研究者编写的免费在线书籍 psychometrics.ai 的配套代码，按书籍六部分组织：从零重建 MiniLM/GPT-2 架构、手推前向与反向传播、自研 Seedling 系列小型语言模型（GPT-2/Llama/Mamba/MoE 等架构，同等数据与种子训练）、LLM 项目生成与自动评分、嵌入相似度的伪因子分析、以及 IRT 综述材料。书籍内容采用 CC BY-NC 4.0 许可，代码采用 MIT 许可。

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

- Seedling 系列 5 种架构的 124M 级模型，统一数据/种子/分词器训练，权重发布于 Hugging Face
- 手推 GPT-2 前向传播与反向传播并对照 PyTorch autograd 校验
- 覆盖 LLM 自动评分、项目生成、嵌入伪因子分析等心理测量方法代码
- 书籍内容 CC BY-NC 4.0、代码 MIT 的双许可结构

## 适用场景

- 学习 transformer 内部机制并将其用于心理测量研究
- 按书籍章节运行项目生成与自动评分示例
- 比较不同架构小模型在相同训练条件下的表现

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: I am a psychologist interested in how artificial intelligence can improve psychometric assessment. This repository h
> L9: The folders follow the six parts of the book. Each one links to the chapter it belongs to.
> L27: **Seedling** is a suite of language models written from scratch in PyTorch to show that psychologists can build and

## 星数曲线

```mermaid
xychart-beta
    title "mistr3ated/ai-psychometrics 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-26"]
    y-axis "stars" 11 --> 25
    line [12, 21, 23, 24, 24]
```

2026-12-07 12 → 2026-12-26 24（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `76e1eb319994` · [字段定义](../../DATASET.md)*
