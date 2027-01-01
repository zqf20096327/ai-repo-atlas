# cxcscmu/Craw4LLM

⭐ 669 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/cxcscmu/Craw4LLM) · [官网](https://arxiv.org/pdf/2502.13347) · 组织维护

**面向 LLM 预训练的高效网络爬虫研究代码**

论文《Craw4LLM: Efficient Web Crawling for LLM Pretraining》的官方代码仓库。基于 ClueWeb22 数据集运行（模拟）爬取，用可配置的评分器（如长度评分、DCLM fastText 模型评分）对文档打分并按选择方法排序产出爬取结果，另附随机爬虫与入度爬虫基线。要求 Python>=3.10 与若干依赖库，ClueWeb22 数据需置于 SSD 以保证效率；爬取结果可经 DCLM 框架用于 LLM 预训练与评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ClueWeb22 数据集的可配置（模拟）爬取流程
- 多评分器打分机制：长度评分与 DCLM fastText 评分，selection_method 决定最终排序
- 附带随机爬虫与入度爬虫基线实现
- 提供 fetch_docs.py 与 access_data.py 提取/查看文档及外链

## 适用场景

- 为 LLM 预训练研究复现论文中的爬取实验
- 在 ClueWeb22 数据上按自定义评分策略筛选语料
- 作为爬虫基线对比的实验参考实现

## 场景标签

 · 领域:LLM 训练数据获取/科研

## 证据(README 行号)

> L3: This repo contains the code for the paper "Craw4LLM: Efficient Web Crawling for LLM Pretraining".
> L7: 1. Request the ClueWeb22 dataset.
> L40: Documents are scored by all scorers in `rating_methods`. In the above configuration file, we set a `length` scorer,

## 星数曲线

```mermaid
xychart-beta
    title "cxcscmu/Craw4LLM 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 667 --> 670
    line [668, 669, 669]
```

2026-12-24 668 → 2027-01-01 669（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `425a00fd4dcd` · [字段定义](../../DATASET.md)*
