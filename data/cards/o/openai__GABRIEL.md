# openai/GABRIEL

⭐ 457 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/openai/GABRIEL) · 组织维护

**给社会/数据科学家用 GPT API 从文本图像音频生成量化测量数据集**

OpenAI 官方的 Python 库，将非结构化语料转为可分析数据集：提供 rate/rank/classify/extract 等 19 个测量与数据清洗函数，覆盖打分、排序、分类、抽取、去重、去标识等任务。内置提示打包、自动并行（上限 650 并发）、重试、断点续跑、原始响应日志与审计 UI。支持 text/entity/pdf/image/audio/web 模态与网页搜索。需 OpenAI API key，以 PyPI 包与教程 notebook 形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个测量/清洗/辅助函数，输出 pandas DataFrame
- 自动并行、重试、断点续跑与原始响应日志
- 支持文本/图像/音频/PDF/web 多模态与自定义 prompt 通道
- 教程 notebook、slides 与带验证实验的论文

## 适用场景

- 测量演讲/推文等文本的属性得分并做实证研究
- 批量分类商品图片或访谈片段
- 去重合并职位名称、匹配专利与产品名
- 用合成人物模拟政策意见调查

## 场景标签

`多模态` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **GABRIEL** (Generalized Attribute Based Ratings Information Extraction Library) turns messy qualitative corpora int
> L28: - 📊 **Quantitative outputs** – ratings (0–100), grounded comparisons, classifications, and structured extractions r

## 星数曲线

```mermaid
xychart-beta
    title "openai/GABRIEL 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 448 --> 458
    line [449, 450, 451, 452, 453, 454, 455, 456, 457, 457]
```

2026-11-27 449 → 2026-12-26 457（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7fc7378b188e` · [字段定义](../../DATASET.md)*
