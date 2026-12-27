# kzw-ai/word-learning-system

⭐ 25 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kzw-ai/word-learning-system) · [官网](https://learnchinese.kzwbelieve.top) · 个人维护 · 中文 README

**面向汉语中级学习者的 HSK 词汇自适应学习网站**

源自北京大学硕士论文的词汇学习网站，覆盖 HSK 1-4 约 1,400 词：每词按汉字→词→搭配→句子→练习五步学习，学习前按 VKS 五级自评定起点；复习调度分学习阶段（固定间隔规则）与巩固阶段（改进 SM-2），调度完全由答题历史推导。学习材料由语料库与 NLP 流水线（jieba 分词、词频、互信息搭配、句复杂度）批量生成；仓库仅含论文实验的约 60 词材料，完整内容需使用在线站点。技术栈为 Next.js + Flask + SQLite。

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

- VKS 五级自评决定学习起点与复习次数
- 五步学习流程与易混淆词对比练习
- 学习阶段规则 + 改进 SM-2 的两阶段复习调度，跨设备结果一致
- 手写填空题按笔画逐笔判分（移动端默认）

## 适用场景

- HSK 3、4 备考者的词汇系统复习
- 无需注册、以访客身份在手机上学习生词
- 对外汉语教学研究者参考基于语料库的词汇分级与搭配提取方法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: A vocabulary learning website for beginner and intermediate learners of Chinese (HSK levels 1 to 4), built from a ma
> L101: The NLP pipeline that prepares the learning materials (jieba segmentation, corpus word frequency, collocations cho
> L19: - The word lists, collocations, example sentences and the wrong options in multiple-choice questions were produced 

## 星数曲线

```mermaid
xychart-beta
    title "kzw-ai/word-learning-system 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-27"]
    y-axis "stars" 24 --> 27
    line [26, 25, 25]
```

2026-11-28 26 → 2026-12-27 25（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `da3b2b4a2f11` · [字段定义](../../DATASET.md)*
