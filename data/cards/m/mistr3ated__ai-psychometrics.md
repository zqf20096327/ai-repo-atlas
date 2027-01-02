# mistr3ated/ai-psychometrics

⭐ 25 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mistr3ated/ai-psychometrics) · [官网](https://psychometrics.ai) · 个人维护

**心理测量视角研究 AI 的在线书籍配套代码库**

一本免费在线书籍 psychometrics.ai 的配套代码仓库，按书的六个部分组织：Transformer 编解码器复现、前向/反向传播手算示例、Seedling 小型语言模型套件、LLM 项目生成与自动评分方法、嵌入驱动的伪因子分析，以及 IRT 与消融研究。面向心理测量与行为科学研究者，提供可复现的代码与 Hugging Face 模型权重；书籍内容采用 CC BY-NC 4.0 许可，代码采用 MIT 许可。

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

- Seedling 套件：五种架构各以 4 个初始权重种子在相同 200 亿 token 上训练，权重与训练中检查点发布于 Hugging Face
- 复现 MiniLM 编码器与 GPT-2 解码器的逐层实现，含手算前向/反向传播示例
- 覆盖 LLM 自动评分、项目生成、RAG 项目生成、嵌入伪因子分析等心理测量方法代码
- 书籍内容 CC BY-NC 4.0，代码 MIT 双轨许可

## 适用场景

- 从心理测量角度学习 Transformer 与语言模型的内部机制
- 用 LLM 做测验项目生成与作文自动评分研究
- 基于嵌入做量表效度与因子结构的前置检验
- 用统一训练条件的 Seedling 模型做架构对比研究

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: I am a psychologist interested in how artificial intelligence can improve psychometric assessment. This repository h
> L9: The folders follow the six parts of the book. Each one links to the chapter it belongs to.

## 星数曲线

```mermaid
xychart-beta
    title "mistr3ated/ai-psychometrics 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 26
    line [12, 21, 23, 24, 25, 25]
```

2026-12-07 12 → 2027-01-02 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `de145f88c149` · [字段定义](../../DATASET.md)*
