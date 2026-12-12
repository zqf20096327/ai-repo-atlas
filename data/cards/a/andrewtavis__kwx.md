# andrewtavis/kwx

⭐ 79 · Python · BSD-3-Clause · 推送 2026-12-07 · [GitHub](https://github.com/andrewtavis/kwx) · [官网](https://codeberg.org/andrewtavis/kwx) · 个人维护

**多语言关键词抽取工具包：BERT/LDA/TFIDF 提取语料关键词**

基于 Google BERT、隐狄利克雷分配（LDA）与词频-逆文档频率（TFIDF）的多语言关键词抽取 Python 包：提供文本清洗、模型抽取（extract_kws）与可视化（主题数评估、t-SNE、pyLDAvis、词云）的方法套件，支持任意语言的不同程度处理（见 kwx.languages）。特色机制是 prompt_remove_words 交互流程——模型反复重跑直至用户确认移除不合理的词，使输出符合用户直觉。以 PyPI 包分发（Python >=3.12），主仓库托管在 Codeberg，本仓库为其镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种关键词抽取方法：BERT（sentence-transformers 预训练模型）、LDA、TFIDF，外加词频基线
- prompt_remove_words 交互移除不合理词，模型重跑至输出合理
- 可视化模块：主题数评估图、t-SNE、pyLDAvis、词云
- 多语言支持，程度见 kwx.languages

## 适用场景

- 从调研问卷、推文、社交媒体帖子中提取关键词
- 分析研究论文等文本语料的核心词汇
- 对比另一文本体时提取目标语料的独特词（TFIDF 基线）
- 为 LDA 主题做可视化检查并向利益相关者展示词云

## 场景标签

 · 领域:自然语言处理/文本分析

## 证据(README 行号)

> L14: **kwx** is a toolkit for multilingual keyword extraction based on Google's BERT, Latent Dirichlet Allocation and Te
> L61: kwx uses sentence-transformers pretrained models. See their GitHub and documentation for the available models.

## 星数曲线

```mermaid
xychart-beta
    title "andrewtavis/kwx 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 78 --> 80
    line [79, 79]
```

2026-11-13 79 → 2026-12-12 79（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `efc9b05428d2` · [字段定义](../../DATASET.md)*
