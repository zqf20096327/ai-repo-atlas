# mistr3ated/ai-psychometrics

⭐ 25 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mistr3ated/ai-psychometrics) · [官网](https://psychometrics.ai) · 个人维护

**心理学测量 AI 在线书的配套代码库（含 Seedling 模型套件）**

免费在线书籍 psychometrics.ai 的配套代码仓库，作者为心理学研究者。按书六部分组织：Transformer 编解码器复现、前向/反向传播逐步演算、从零编写的 PyTorch 小模型套件 Seedling（五种架构×四个权重种子，权重发布于 Hugging Face）、自动化评分与题目生成、嵌入伪因子分析、论文复现等。书文内容采用 CC BY-NC 4.0 许可，代码为 MIT 许可。仓库以代码示例集形式提供，无安装包或统一安装流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Seedling 套件：五种架构（GPT-2/Llama/Mamba-2/MoE 等）同数据同序训练，各四种种子
- GPT-2 前向传播逐步手算并用代码与 PyTorch autograd 校验
- 自动化评分、LLM 题目生成、嵌入伪因子分析等心理测量代码示例
- 各架构训练成本与验证损失/WikiText-2 指标在 README 中逐一列出

## 适用场景

- 跟随书籍章节复现深度学习与心理测量结合的代码示例
- 研究同一数据与种子下不同模型架构的差异
- 用嵌入方法做因子分析、信度与测量不变性检查
- 用本地 LLM 或 RAG 生成心理测量题目

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: I am a psychologist interested in how artificial intelligence can improve psychometric assessment. This repository h
> L9: The folders follow the six parts of the book. Each one links to the chapter it belongs to.
> L25: |`seedling`|Seedling, an LLM written from the ground up (see below)|Seedling|

## 星数曲线

```mermaid
xychart-beta
    title "mistr3ated/ai-psychometrics 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 26
    line [12, 21, 23, 24, 25, 25]
```

2026-12-07 12 → 2027-01-01 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `75f6c524c54d` · [字段定义](../../DATASET.md)*
