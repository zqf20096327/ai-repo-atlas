# lunarwhite/covid-social-analysis

⭐ 43 · HTML · MIT · 推送 2026-11-14 · [GitHub](https://github.com/lunarwhite/covid-social-analysis) · 个人维护 · 中文 README

**疫情微博文本情感分析与可视化的机器学习项目**

基于 Python 3.6 与 scikit-learn 0.24.2 的分析项目：手动爬取疫情背景下微博文本与评论，经数据清洗、jieba 分词、textRank 关键词分析后，分别用 SO-PMI 情感词典扩展、K-means/DBSCAN/层次聚类、多维情感词典三类方法做情感与心态分析，用 pyecharts 和 matplotlib 可视化。面向数据分析和 NLP 学习者，需自行 clone 源码并配置环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SO-PMI 新词发现与心态词典扩展
- K-means/DBSCAN/层次三种聚类
- jieba 分词与 textRank 关键词分析
- pyecharts 与 matplotlib 可视化

## 适用场景

- 分析疫情背景下微博文本的情感倾向
- 学习中文文本情感分析完整流程
- 对微博评论做多维度心态分析并可视化

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L22: - 手动爬取疫情背景下微博文本与评论，进行情感分析
> L24: - 主要工具包版本为 Python `3.6.10` 和 scikit-learn `0.24.2`

## 星数曲线

```mermaid
xychart-beta
    title "lunarwhite/covid-social-analysis 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-16", "2026-12-18"]
    y-axis "stars" 42 --> 45
    line [44, 43, 43]
```

2026-11-19 44 → 2026-12-18 43（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-25 · 置信度 mid · 依据 README sha `1e689624c3bf` · [字段定义](../../DATASET.md)*
