# rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection

⭐ 96 · 推送 2026-12-27 · [GitHub](https://github.com/rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection) · 个人维护

**面向讽刺检测任务的三万条新闻标题标注数据集**

从 TheOnion（讽刺类标题）与 HuffPost（真实新闻标题）两个网站收集的新闻标题数据集，共 28,619 条记录，每条含 is_sarcastic 标签、headline 文本与原文链接三个字段，以 JSON Lines 格式发布。README 提供 Python 读取示例、与 Semeval Twitter 数据集的统计对比表、两类标题的词云可视化及学术论文引用条目。数据以标签质量与文本规范程度相对 Twitter 噪声数据集更低为特点。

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

- 28,619 条记录（13,635 条讽刺 / 14,984 条非讽刺），标注为 is_sarcastic 0/1
- 数据来源为 TheOnion 与 HuffPost 的新闻标题，以 JSON Lines 格式发布
- 每条记录附原文链接（article_link），可用于收集补充数据
- 提供 json.loads 读取示例与词云探索图

## 适用场景

- 训练或评估讽刺检测分类模型
- 为 NLP 教学与实验准备标注语料
- 对比新闻标题与 Twitter 文本在词向量覆盖率上的差异

## 场景标签

 · 领域:自然语言处理/数据集

## 证据(README 行号)

> L7: To overcome the limitations related to noise in Twitter datasets, this **Headlines dataset for Sarcasm Detection** i
> L14: ## Data
> L17: * ```is_sarcastic```: 1 if the record is sarcastic otherwise 0

## 星数曲线

```mermaid
xychart-beta
    title "rishabhmisra/News-Headlines-Dataset-For-Sarcasm-Detection 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-29"]
    y-axis "stars" 95 --> 97
    line [96, 96]
```

2026-12-25 96 → 2026-12-29 96（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a6d108649433` · [字段定义](../../DATASET.md)*
