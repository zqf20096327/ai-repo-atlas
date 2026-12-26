# kzw-ai/word-learning-system

⭐ 25 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kzw-ai/word-learning-system) · [官网](https://learnchinese.kzwbelieve.top) · 个人维护 · 中文 README

**面向 HSK3/4 汉语学习者的自适应词汇学习网站**

源自北京大学硕士论文的中级汉语词汇学习系统：每个词按字→词→搭配→句→练习五步学习，按论文规则（学习阶段固定复习次数+修正 SM-2 巩固阶段）安排复习，并记录答题时间与改答行为供研究分析。词表、搭配与例句由语料库（BCC+自建教材语料）和 NLP 流水线批量制作后经人工审校。仓库含论文实验期约 60 词的资料；HSK 全量资料与音频不在仓库内，需用在线站点获取完整内容。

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

- 五步学习流程与 VKS 五级自评定起点
- 学习阶段规则+修正 SM-2 巩固阶段复习调度，完全由答题历史推导
- 手写填空题逐笔判分，移动端默认手写
- 基于语料词频、互信息搭配与句子复杂度的资料制作流水线

## 适用场景

- HSK 3/4 学习者按遗忘规律安排词汇复习
- 对比练习易混淆词
- 多设备间同步学习进度

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L8: A vocabulary learning website for intermediate learners of Chinese (HSK levels 3 and 4), built from a master's thesi
> L100: The NLP pipeline that prepares the learning materials (jieba segmentation, corpus word frequency, collocations cho
> L91: - **Corpus-driven word selection**: word frequencies from the BCC corpus (billions of characters) and a self-built 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b941618ac7ed` · [字段定义](../../DATASET.md)*
