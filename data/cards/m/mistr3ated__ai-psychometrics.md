# mistr3ated/ai-psychometrics

⭐ 23 · HTML · MIT · 推送 2026-12-14 · [GitHub](https://github.com/mistr3ated/ai-psychometrics) · [官网](https://psychometrics.ai) · 个人维护

**心理学研究者用 AI/深度学习做心理测量配套代码**

配套免费在线书 psychometrics.ai 的代码仓库，作者为心理学研究者。代码按书的六个部分组织：Transformer 编码器/解码器解构、GPT-2 前向与反向传播逐数推演、从零实现的 GPT 风格模型 Seedling（v1 约 50M、v2 约 124M 参数），以及心理测量应用——RAG 试题生成、零样本评分、嵌入语义效度与伪因子分析、作文评分模型等。书的文本采用 CC BY-NC 4.0，代码采用 MIT 许可。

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

- 按书六部分组织，覆盖从 Transformer 基础到心理测量混合分析
- Seedling：PyTorch 从零实现的 GPT 风格 LLM，含 v1/v2 两个版本
- 心理测量应用：RAG 试题生成、零样本评分、伪因子与不变性检验
- 基于 T5、Phi-4-mini、NPCR 等论文复现作文评分模型

## 适用场景

- 学习 Transformer 与 LLM 内部机制并结合心理测量场景
- 为心理测量生成试题或对开放文本作自动评分
- 用嵌入做量表效度与测量不变性分析

## 场景标签

`教程课程` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: # AI psychometrics: code for the book
> L5: I am a psychologist interested in how artificial intelligence can improve psychometric assessment. This repository h
> L9: The folders follow the six parts of the book. Each one links to the chapter it belongs to.

## 星数曲线

```mermaid
xychart-beta
    title "mistr3ated/ai-psychometrics 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11 --> 24
    line [12, 21, 23, 23]
```

2026-12-07 12 → 2026-12-17 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9e1166481349` · [字段定义](../../DATASET.md)*
