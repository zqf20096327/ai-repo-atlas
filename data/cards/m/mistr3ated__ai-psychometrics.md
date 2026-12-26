# mistr3ated/ai-psychometrics

⭐ 24 · HTML · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mistr3ated/ai-psychometrics) · [官网](https://psychometrics.ai) · 个人维护

**为心理学家提供 LLM 心理测量应用的教学书配套代码库**

免费在线书 psychometrics.ai 的配套代码，按书六部分组织：从零重构 MiniLM/GPT-2 架构并手推前向与反向传播；从零用 PyTorch 训练 Seedling 系列 1.24 亿参数小模型（GPT-2/Llama/Mamba/MoE 五种架构，统一数据与种子，权重发布在 Hugging Face）；提供 Ollama 本地模型生成测验题目、RAG 出题、零样本作文评分、嵌入伪因子分析等章节代码。面向心理测量研究者与学习者，代码 MIT 许可，书内容为 CC BY-NC 4.0。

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

- Seedling 系列：5 种架构（GPT-2/Llama/Llama-deep/MoE/Mamba）统一数据与种子的对照训练
- 手推 GPT-2 前向与反向传播并对照 PyTorch autograd 验证
- Ollama 本地模型生成测验题目与 RAG 出题流程
- 嵌入驱动的伪信度/伪因子分析/测量不变性检验

## 适用场景

- 学习 transformer 内部机制并应用于心理测量
- 用本地 LLM 生成心理测验题目
- 对量表条目做嵌入语义分析
- 复现作文自动评分研究（NPCR、ArTS、QLoRA）

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L5: I am a psychologist interested in how artificial intelligence can improve psychometric assessment. This repository h
> L9: The folders follow the six parts of the book. Each one links to the chapter it belongs to.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3ebf9a0cba4a` · [字段定义](../../DATASET.md)*
