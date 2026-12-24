# yarielorozco6-alt/Covid-Social-Analysis

⭐ 59 · HTML · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yarielorozco6-alt/Covid-Social-Analysis) · 个人维护 · 中文 README

**对疫情期微博文本做机器学习情感分析与可视化**

面向科研的分析项目：手动爬取疫情期微博帖子与评论，经清洗、停用词过滤、jieba 分词、textRank 关键词提取等预处理后，尝试三种分析路径——K-means/DBSCAN/层次聚类、SO-PMI 新词发现与心态词典扩展、多维情感词典分析，最后用 pyecharts 与 matplotlib 可视化。环境为 Python 3.6.10 与 scikit-learn 0.24.2，通过 conda 虚拟环境与 requirements.txt 安装。数据为手动爬取，README 未提供自动抓取脚本说明。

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

- 三种情感分析路径：聚类、情感词典、多维情感分析
- 工作流含爬取、预处理（jieba 分词/textRank）到可视化四阶段
- 基于 SO-PMI 的新词发现与心态词典扩展

## 适用场景

- 复现疫情期微博舆论的情感分析流程
- 学习情感词典构建与 SO-PMI 新词发现方法
- 对中文社交媒体文本做聚类与可视化分析

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L9: This project analyzes social media user attentiveness to COVID-19 using ML-based methods. Weibo posts and comments f
> L11: Three approaches were tried: clustering, an emotion dictionary, and multi-dimensional emotion analysis (分别尝试聚类、情感词典

## 星数曲线

```mermaid
xychart-beta
    title "yarielorozco6-alt/Covid-Social-Analysis 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15 --> 63
    line [19, 22, 49, 57, 59]
```

2026-12-17 19 → 2026-12-24 59（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `90c8d9e61fe7` · [字段定义](../../DATASET.md)*
