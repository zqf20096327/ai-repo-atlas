# SadeemAlharthi/A-New-Benchmark-Dataset-for-Arabic-Fake-News-Detection

⭐ 11 · Jupyter Notebook · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/SadeemAlharthi/A-New-Benchmark-Dataset-for-Arabic-Fake-News-Detection) · 组织维护

**面向研究者的阿拉伯语假新闻推文标注数据集（5,165 条）**

发布 AFNT（Arabic Fake News Tweets）数据集，含 5,165 条经标注的阿拉伯语推文（假新闻 2,278 条、真新闻 2,887 条），由两个事实核查账号（Anti-rumors Authority、Misbar）做分类依据，采集自 2020 年 10 月至 2021 年 6 月。提供推文 ID 文件与已标注 CSV（含标签、清洗后文本与归一化的数值特征），并附 TWARC notebook 与 Hydrator 两种水合（hydrate）指南，需 Twitter 开发者账号。许可为 CC BY-NC-SA 4.0。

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

- 5,165 条已标注阿拉伯语假新闻推文（fake/truth 双类标签）
- CSV 含预处理文本与 min-max 归一化数值特征
- 提供 TWARC notebook 与 Hydrator 两种推文水合路径

## 适用场景

- 训练和评测阿拉伯语假新闻检测模型
- 作为阿拉伯语 NLP 基准数据集做对比实验
- 研究社交媒体可信度分类任务

## 场景标签

 · 领域:NLP/数据集

## 证据(README 行号)

> L2: One of the problems faced concerning Arabic fake news detection is the scarcity of Arabic datasets. We believe it is
> L16: - The AFNT_Dataset.csv file contains the 5,165 labeled tweets used in the experiments.
> L49: This dataset is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public L

## 星数曲线

```mermaid
xychart-beta
    title "SadeemAlharthi/A-New-Benchmark-Dataset-for-Arabic-Fake-News-Detection 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-11-29 11 → 2026-11-30 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8e3908057b79` · [字段定义](../../DATASET.md)*
