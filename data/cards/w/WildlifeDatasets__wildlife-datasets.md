# WildlifeDatasets/wildlife-datasets

⭐ 225 · Jupyter Notebook · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/WildlifeDatasets/wildlife-datasets) · [官网](https://wildlifedatasets.github.io/wildlife-datasets/) · 组织维护

**野生动物个体重识别数据集工具包：63 个数据集统一格式**

面向野生动物个体重识别（Re-ID）的开源工具包，核心是数据集 zoo：汇总 63 个公开数据集与 3 个元数据集，提供批量下载与统一格式转换、标签修正、数据集划分与评估指标等工具。与姊妹项目 WildlifeTools 配合训练重识别模型（如 MegaDescriptor）。以 Python 包发布，pip 一行安装，含 Jupyter 示例；AGPL-3.0 许可，商业闭源使用需另行联系获取商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 汇总 63 个公开野生动物重识别数据集与 3 个元数据集
- 批量下载并转换为统一格式，可修正错误标签
- 提供数据集划分、评估指标等附加功能
- 与 WildlifeTools 协同训练重识别模型

## 适用场景

- 为野生动物个体识别方法开发获取和准备基准数据集
- 在已标注数据库中对新图片分类个体
- 在未标注数据库中对个体做聚类

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9:  Pipeline for wildlife re-identification including dataset zoo, training tools and trained models. Usage includes cl
> L24: The aim of the project is to provide a comprehensive overview of datasets for wildlife individual re-identification
> L26: - overview of 63 publicly available wildlife re-identification datasets and 3 metadatasets.

## 星数曲线

```mermaid
xychart-beta
    title "WildlifeDatasets/wildlife-datasets 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 217 --> 226
    line [218, 219, 220, 221, 222, 223, 225, 224, 225, 225]
```

2026-11-17 218 → 2026-12-16 225（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c6b4931c0760` · [字段定义](../../DATASET.md)*
