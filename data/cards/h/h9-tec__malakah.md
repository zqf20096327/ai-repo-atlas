# h9-tec/malakah

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/h9-tec/malakah) · [官网](https://huggingface.co/collections/HeshamHaroon/malakah-dhad-90m-6b2a6ada5e9fcb5fd8b2b1ce) · 个人维护

**从零训练 90M 阿拉伯语模型并在 CPU 上复评其失败**

该仓库提供 Dhad 90M——从随机权重在 30 亿阿拉伯语 token 上预训练的稠密因果解码器（Llama 架构、GQA、SwiGLU），以及 Chat/CE/Align 微调检查点和 246,240 参数课堂模型，全部托管于 Hugging Face。核心材料是 1,536 条已录制的生成答案，可在笔记本 CPU 上无需 GPU、API key 或模型下载重新评分；另附 8 题/情境的互换实验、训练记录与失败分析。面向想研究小型语言模型学到什么的教育者与学习者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个检查点托管于 Hugging Face（4 个 90M 变体 + 课堂模型）
- 1,536 条录制生成可在 CPU 上重新评分，无需 GPU、API key 或下载
- 246,240 参数课堂模型可在 100 次 CPU 更新内重训
- 32k BPE 分词器在阿拉伯语形态边界内学习合并（MorphBPE 思路）

## 适用场景

- 在笔记本 CPU 上复现并研究小模型的属性绑定失败
- 教学场景中亲手训练一个微型解码器
- 按 8 题互换设计检验模型是否只会复制第一个答案

## 场景标签

`模型评测` `模型训练` `微调` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L5: **Build a small Arabic language model. Find out what it learned by changing a single word.**
> L15: We trained **Dhad 90M** from random weights on three billion Arabic tokens. Its validation loss kept falling. It st
> L61: Python 3.10+ is enough. These commands score **1,536 recorded generations**. They need no GPU, API key, model downl

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/malakah 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-24 4 → 2026-12-26 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `89e5b2e5bc09` · [字段定义](../../DATASET.md)*
