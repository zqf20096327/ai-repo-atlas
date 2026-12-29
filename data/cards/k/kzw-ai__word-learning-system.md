# kzw-ai/word-learning-system

⭐ 25 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kzw-ai/word-learning-system) · [官网](https://learnchinese.kzwbelieve.top) · 个人维护 · 中文 README

**面向 HSK 1–4 学习者的自适应中文词汇学习网站**

覆盖 2025 年 HSK 3.0 大纲 1–4 级共 1,989 个词的在线词汇学习系统，每词按汉字、词义、搭配、例句、练习五步展开，支持逐笔手写评分、易混词对比练习和全部内容的音频。复习调度采用 VKS 自评分级加改进 SM-2 算法，进度完全由作答历史推导。源自北京大学硕士论文，词表与语料按论文方法构建；HSK 1–2 及 2025 新增词的练习材料由大语言模型批量撰写并交叉核对。托管站免费、免注册，本地副本仅含论文实验的约 60 词材料。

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

- 每词五步学习流程，VKS 五级自评决定起始步骤与复习次数
- 逐笔手写评分（手机或鼠标），选择题默认手写填空
- 基于改进 SM-2 的复习调度，调度完全由作答历史推导
- 154 组易混词对比练习与 BCC 语料驱动的词频分级

## 适用场景

- 按 HSK 1–4 级系统地学中文词汇并复习
- 练习汉字逐笔手写并自动判分
- 对比辨析容易混淆的中文词语
- 多设备间同步学习进度

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L109: The NLP pipeline that prepares the learning materials (jieba segmentation, corpus word frequency, collocations cho
> L61: - The word lists, collocations, example sentences and the wrong options in multiple-choice questions were produced 

## 星数曲线

```mermaid
xychart-beta
    title "kzw-ai/word-learning-system 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-30 25 → 2026-12-29 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7e4a10c7d02f` · [字段定义](../../DATASET.md)*
