# rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection

⭐ 96 · 推送 2026-12-24 · [GitHub](https://github.com/rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection) · 个人维护

**面向讽刺检测任务的新闻标题标注数据集（28,619 条）**

用于讽刺检测任务的新闻标题数据集，从 TheOnion 采集讽刺标题、从 HuffPost 采集非讽刺标题，共 28,619 条记录（讽刺 13,635 条、非讽刺 14,984 条）。每条记录含 is_sarcastic、headline、article_link 三个字段，以 JSON Lines 格式提供并附带 Python 读取示例。相比基于标签监督的 Twitter 数据集，标题由专业人员撰写、语言正式、自包含，标注噪音更低。数据集配套 AI Open 论文，也可在 Kaggle 与 Hugging Face Hub 获取。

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

- 28,619 条标注记录，讽刺/非讽刺两类各约半数
- 三字段结构：is_sarcastic、headline、article_link
- 以 JSON Lines 发布，附 Python json.loads 读取代码
- 配套 AI Open 论文，并在 Kaggle 与 Hugging Face Hub 分发

## 适用场景

- 训练与评估讽刺检测模型
- 作为替代含噪 Twitter 数据的文本分类数据源
- 构建补充数据时通过 article_link 回溯原始文章

## 场景标签

 · 领域:自然语言处理/数据集

## 证据(README 行号)

> L1: # News-Headlines-Dataset-For-Sarcasm-Detection
> L14: ## Data
> L42: |# Records|28,619|3,000|

## 星数曲线

```mermaid
xychart-beta
    title "rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 95 --> 97
    line [96, 96]
```

2026-12-25 96 → 2026-12-26 96（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a19efff1088a` · [字段定义](../../DATASET.md)*
