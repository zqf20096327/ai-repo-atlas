# lucasmaystre/choix

⭐ 210 · Jupyter Notebook · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lucasmaystre/choix) · 个人维护

**基于 Luce 选择公理的排序推断 Python 库**

choix 是一个 Python 库，提供基于 Luce 选择公理的概率模型推断算法，用于从成对比较、部分排序、Top-1 选择列表和网络选择计数四类数据中推断模型参数（Bradley-Terry、Plackett-Luce、Network Choice Model 等）。内置 Luce Spectral Ranking、Minorization-Maximization、Rank Centrality、期望传播近似贝叶斯推断等多种算法，通过 PyPI 安装，并提供入门 notebook 与 API 文档。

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

- 支持成对比较、部分排序、Top-1 列表、网络选择计数四类数据
- 提供 Luce Spectral Ranking、MM、Rank Centrality、EP 等多种推断算法
- 通过 PyPI 安装并附入门 notebook

## 适用场景

- 从成对比较数据推断物品分数并排序
- 分析网络节点流量对应的偏好（ChoiceRank）
- 聚合部分排序数据进行排名学习

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: `choix` is a Python library that provides inference algorithms for models based on Luce\'s choice axiom. These proba
> L14: `choix` makes it easy to infer model parameters from these different types of data, using a variety of algorithms:

## 星数曲线

```mermaid
xychart-beta
    title "lucasmaystre/choix 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 206 --> 211
    line [207, 208, 209, 210, 210]
```

2026-12-09 207 → 2027-01-02 210（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `827ace485747` · [字段定义](../../DATASET.md)*
