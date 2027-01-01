# pykeen/pykeen

⭐ 2,061 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/pykeen/pykeen) · [官网](https://pykeen.readthedocs.io/en/stable/) · 组织维护

**面向研究者训练与评估知识图谱嵌入模型的 Python 库**

PyKEEN 是用于训练和评估知识图谱嵌入模型的 Python 包，支持多模态信息融合。内置 37 个数据集、5 个归纳式数据集、22 种表示、34 种交互函数与 40 种模型，通过 pipeline 函数提供高层入口，默认采用 sLCWA 训练与基于排名的评估。各模型、训练循环、TriplesFactory 遵循统一 API，可扩展替换；需 Python 3.11+，可从 PyPI 或 GitHub 源码安装，文档含自定义数据集与链接预测教程。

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

- 内置 37 个数据集与 5 个归纳式数据集
- 实现 40 种模型与 34 种交互函数
- pipeline 函数提供训练与评估的高层入口
- 模型、训练循环、TriplesFactory 遵循统一可替换 API

## 适用场景

- 在标准 KG 数据集上训练 TransE 等嵌入模型并做链接预测评估
- 用自带数据加载自定义三元组数据集做知识图谱补全实验
- 对比不同交互函数/表示方法在链接预测任务上的表现

## 场景标签

`知识图谱` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L32:  PyKEEN ( P ython K nowl E dge E mbeddi N gs) is a Python package designed to
> L33:  train and evaluate knowledge graph embedding models (incorporating multi-modal information).
> L234: The following 40 models are implemented by PyKEEN.

## 星数曲线

```mermaid
xychart-beta
    title "pykeen/pykeen 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2052 --> 2062
    line [2053, 2054, 2055, 2056, 2055, 2057, 2058, 2057, 2058, 2059, 2060, 2061, 2061]
```

2026-12-02 2,053 → 2027-01-01 2,061（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e48322aa0028` · [字段定义](../../DATASET.md)*
