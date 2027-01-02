# kzw-ai/zici-learn-chinese

⭐ 25 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kzw-ai/zici-learn-chinese) · [官网](https://learnchinese.kzwbelieve.top) · 个人维护 · 中文 README

**面向中文学习者的 HSK 1-4 自适应词汇学习网站**

Web 应用，教授 HSK 1-4（2025 大纲）共 1,989 个词：汉字结构、词义、搭配、例句、手写练习与复习。学习起点由学习者的 VKS 五级自评决定，答题正误、耗时与改选次数决定后续复习调度；复习分学习阶段与基于改进 SM-2 的巩固阶段。来自北京大学硕士论文，词表与例句由语料库流程与 LLM 批量生成后交叉校对。Web 端用 Next.js + Flask 构建，全量词表与录音不在仓库内，本地仅提供 100 词样例。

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

- 每词五步学习流程，VKS 自评决定起始步骤
- 按答题正误/耗时/改选次数驱动复习调度（改进 SM-2）
- 逐笔手写评分，支持手机与鼠标书写
- 基于 BCC 语料库与依存句法的搭配与易混词对练习

## 适用场景

- 备考 HSK 1-4 词汇
- 系统学习汉字字形、搭配与例句
- 用间隔复习维持词汇记忆

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L7: Zici (字词, *zìcí*, “characters and words”) teaches the 1,989 words of HSK 1 to 4 (the 2025 syllabus) one at a time: h
> L61: - The word lists, collocations, example sentences and the wrong options in multiple-choice questions were produced 
> L126: The NLP pipeline that prepares the learning materials (jieba segmentation, corpus word frequency, collocations cho

## 星数曲线

```mermaid
xychart-beta
    title "kzw-ai/zici-learn-chinese 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-31 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `74a12b0d6813` · [字段定义](../../DATASET.md)*
