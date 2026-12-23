# mistr3ated/ai-psychometrics

⭐ 24 · HTML · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mistr3ated/ai-psychometrics) · [官网](https://psychometrics.ai) · 个人维护

**心理测量 AI 图书的配套代码库：模型重建与评测示例**

一本在线图书 psychometrics.ai 的配套代码仓库，作者为心理学家。内容按书的六个部分组织：手工重建 MiniLM/GPT-2 架构、前向/反向传播与优化的逐步实现、从零编写的 Seedling 系列小模型（GPT-2/Llama/Mamba/MoE 变体，权重发布于 Hugging Face）、LLM 项目生成与评分方法、嵌入驱动的心理测量学分析，以及论文复现。书文采用 CC BY-NC 4.0 许可，代码采用 MIT 许可。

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

- Seedling 系列 5 个小模型统一训练条件，仅架构不同（124M-326M 参数）
- 从零重建 MiniLM 编码器与 GPT-2 解码器并逐步手推前向/反向传播
- 覆盖 LLM 评分、项目生成、嵌入心理测量分析与 IRT 综述代码
- 书文 CC BY-NC 4.0、代码 MIT 的双许可结构

## 适用场景

- 学习 transformer 内部机制并复现每一步计算
- 复用 LLM 自动评分与项目生成的示例代码
- 用嵌入方法做心理测量学预分析（效度/信度/不变性）

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: I am a psychologist interested in how artificial intelligence can improve psychometric assessment. This repository h
> L9: The folders follow the six parts of the book. Each one links to the chapter it belongs to.

## 星数曲线

```mermaid
xychart-beta
    title "mistr3ated/ai-psychometrics 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 11 --> 25
    line [12, 21, 23, 24, 24]
```

2026-12-07 12 → 2026-12-23 24（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `42a7477ce559` · [字段定义](../../DATASET.md)*
