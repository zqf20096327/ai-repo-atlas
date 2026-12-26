# kzw-ai/word-learning-system

⭐ 25 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kzw-ai/word-learning-system) · [官网](https://learnchinese.kzwbelieve.top) · 个人维护 · 中文 README

**面向 HSK 3/4 中级汉语学习者的自适应词汇学习网站**

源自北京大学硕士论文的词汇学习系统：每个词按字→词→搭配→句子→练习五步学习，先做 VKS 五级自评决定起点；复习调度分学习阶段（按论文 Table 4.2 规则）与巩固阶段（改进版 SM-2），调度完全由答题历史推导，多设备结果一致。学习资料（600 HSK4 + 300 HSK3 词）由语料库与 NLP 流水线批量制作并经作者人工审核；仓库含 60 词论文实验材料，HSK 批量资料与音频不在仓库内。前端 Next.js 15，后端 Flask 2 + SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VKS 五级自评决定学习起点与复习次数（A 级 5 次、E 级 2 次）
- 学习阶段 + 改进版 SM-2 巩固阶段的两段式复习调度，纯由答题历史推导
- 手写填空题按笔画逐笔判分，支持鼠标书写
- 近义词易混词对比练习，先分开学后对比

## 适用场景

- 中级汉语学习者系统学习 HSK 3/4 词汇并按遗忘曲线复习
- 对外汉语教学研究者参考论文配套的学习行为记录设计
- 本地部署复现论文教学实验材料（60 词）

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L98: The NLP pipeline that prepares the learning materials (jieba segmentation, corpus word frequency, collocations chos
> L89: - **Corpus-driven word selection**: word frequencies from the BCC corpus (billions of characters) and a self-built 

## 星数曲线

```mermaid
xychart-beta
    title "kzw-ai/word-learning-system 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [26, 25, 25]
```

2026-11-27 26 → 2026-12-26 25（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e431a6cc07ae` · [字段定义](../../DATASET.md)*
