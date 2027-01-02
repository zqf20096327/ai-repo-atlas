# rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection

⭐ 96 · 推送 2026-12-28 · [GitHub](https://github.com/rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection) · 个人维护

**NLP 研究者的讽刺检测新闻标题数据集（28,619 条）**

用于讽刺检测任务的新闻标题数据集，从 TheOnion（讽刺类）和 HuffPost（非讽刺类）两个新闻网站采集，共 28,619 条记录，含 13,635 条讽刺与 14,984 条非讽刺样本。每条记录含 is_sarcastic 标签、headline 文本和 article_link 原文链接三个字段，以 JSON Lines 格式提供，README 给出 Python json.loads 读取示例。相比基于标签监督采集的 Twitter 数据集，标注噪声更低、文本更正式、自包含无上下文依赖。配套 AI Open 论文，发布于 Kaggle 与 Hugging Face Hub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28,619 条新闻标题，讽刺/非讽刺二分类标注
- JSON Lines 格式，README 提供 json.loads 读取代码
- 数据来自 TheOnion 与 HuffPost 两个新闻网站
- 配套 AI Open 论文并附引用格式

## 适用场景

- 训练和评测讽刺检测模型
- 作为 NLP 课程的文本二分类教学数据
- 对比 Twitter 噪声数据集与正式文本数据集的标签质量差异

## 场景标签

 · 领域:NLP/数据集

## 证据(README 行号)

> L1: # News-Headlines-Dataset-For-Sarcasm-Detection
> L14: ## Data
> L66: 1. Misra, Rishabh and Prahal Arora. "Sarcasm Detection using News Headlines Dataset." AI Open (2023).

## 星数曲线

```mermaid
xychart-beta
    title "rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 95 --> 97
    line [96, 96]
```

2026-12-25 96 → 2027-01-02 96（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `06954993676e` · [字段定义](../../DATASET.md)*
