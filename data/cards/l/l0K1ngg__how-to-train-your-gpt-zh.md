# l0K1ngg/how-to-train-your-gpt-zh

⭐ 753 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/l0K1ngg/how-to-train-your-gpt-zh) · [官网](https://space.bilibili.com/20607571) · 个人维护 · 中文 README

**面向 Python 开发者的中文 GPT 从零手写教程（12 章+28 篇专题）**

基于 raiyanyahya/how-to-train-your-gpt 的中文改编教程：12 章正文加 28 篇专题讲解，逐步手写 BPE 分词器、RoPE、注意力、Transformer 块、训练循环与推理引擎，采用 LLaMA 3 风格组件（RMSNorm、SwiGLU、权重共享）。中文版新增中文维基语料训练章节、魔搭社区（ModelScope）免费 GPU 一键运行 notebook，并加入 184 条中文版注更正原文错误、补充国内镜像与 Qwen/DeepSeek 示例。前置要求仅 Python 基础。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 章正文 + 28 篇专题，每行代码带中文注释说明做什么与为什么
- 新增中文训练章节：自训中文分词器，汉字 token 数从 1.89 降至 0.76
- ModelScope 免费 GPU notebook，国内无需翻墙即可运行
- 默认 1700 万参数迷你模型 CPU 几分钟可跑完

## 适用场景

- 从零理解 Transformer 与注意力机制的每一步计算
- 亲手实现并训练一个可中文续写的 GPT 模型
- 查阅 RoPE/RMSNorm/SwiGLU/KV cache 等组件的专题讲解
- 用 ModelScope 免费 GPU 在国内环境跑通训练流程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L12: > *一本从零开始、亲手做出世界级语言模型的指南。讲解按 5 岁小孩能听懂的标准来，代码按工程师的标准来写。*
> L30: 这是一本 **12 章、7500 多行的交互式教程**，教你从零开始搭建、训练并运行一个现代语言模型。ChatGPT、Claude、LLaMA、Mistral 用的都是这一类架构。
> L34: 你不会只是「读」一遍 Transformer，而是**每一行都自己写**：分词器、嵌入、注意力、训练循环、推理引擎。每一行代码都有注释，说清楚它**做了什么**、**为什么要这样做**。

## 星数曲线

```mermaid
xychart-beta
    title "l0K1ngg/how-to-train-your-gpt-zh 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 827
    line [8, 10, 371, 434, 454, 575, 668, 696, 709, 713, 732, 753]
```

2026-12-03 8 → 2026-12-16 753（+745）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `583eb9f66d93` · [字段定义](../../DATASET.md)*
