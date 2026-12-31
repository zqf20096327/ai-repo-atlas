# SC-Lab-Go/HuggingGraph

⭐ 15 · Python · 推送 2026-10-31 · [GitHub](https://github.com/SC-Lab-Go/HuggingGraph) · [官网](https://ai-supply-chain.github.io/) · 组织维护

**给研究者提供 Hugging Face 生态供应链关系图数据集**

HuggingGraph 是一个有向异构图数据制品，描述 Hugging Face 模型、数据集、Space、库、许可证、任务、agent 框架与 GitHub 仓库之间的供应链关系。仓库发布 v0–v3 四个版本的 DOT 图文件，v3 基于 2026 年 10 月 2 日快照，含约 766 万条边、311 万个节点、17 类关系（如 finetune/quantized/trained_on 等）。同时提供构建该图的 17 个 Python 脚本源码管线、迁移兼容说明，以及 NetworkX/pydot 加载与 Graphviz 子图可视化示例。配套 CIKM 2025 论文，面向研究者、审计者与政策制定者，用于依赖的前向/后向溯源及安全、偏见、许可风险调查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- v3 图含 7,666,919 条边、3,117,399 个节点、17 类关系
- 发布 v0–v3 DOT 文件，旧版本保留用于可复现性
- 提供 17 个图的构建脚本源码管线（source/ 目录）
- 给出类型化节点 ID 前缀与 edge_type 边模式及迁移指南

## 适用场景

- 溯源某个模型的微调/量化/合并上游来源
- 调查数据集到模型的训练数据声明关系
- 审计生态中的许可证与安全、偏见继承风险
- 以 NetworkX 加载子图做大规模图分析

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: HuggingGraph is a directed, heterogeneous graph of supply-chain relationships
> L12: This repository contains artifacts related to the CIKM 2025 paper:
> L254: HuggingGraph supports forward and backward tracing of dependencies, helping

## 星数曲线

```mermaid
xychart-beta
    title "SC-Lab-Go/HuggingGraph 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9a58c0cf2b37` · [字段定义](../../DATASET.md)*
