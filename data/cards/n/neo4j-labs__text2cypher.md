# neo4j-labs/text2cypher

⭐ 246 · Jupyter Notebook · CC0-1.0 · 推送 2026-10-09 · [GitHub](https://github.com/neo4j-labs/text2cypher) · [官网](https://huggingface.co/tomasonjo) · 组织维护

**自然语言转 Cypher 的数据集、评测与微调资源集合**

Neo4j Labs 的实验性仓库，汇集自然语言到 Cypher 查询翻译的相关资源：包含自然语言与 Cypher 查询对及其图信息的评测数据集、评估 LLM 在这些数据集上准确率与性能的 notebook（含逐步指南），以及使用数据集微调 LLM 的 notebook 与脚本。README 自称实验性项目、不属于 Neo4j 支持产品线，欢迎社区通过 PR 或 issue 贡献改进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言与 Cypher 查询对数据集，附图信息用于评测
- 评估 LLM 在 text2cypher 任务上准确率与性能的 notebook
- 基于数据集微调 LLM 的 notebook 与脚本

## 适用场景

- 用现成数据集评测 LLM 的自然语言转 Cypher 能力
- 微调 LLM 提升自然语言到 Cypher 的翻译效果
- 查找 text2cypher 领域的公开训练与评测资源

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L5: Repository for resources related to translating natural language into Cypher queries.
> L9: Includes datasets of natural language and corresponding Cypher query pairs, along with graph information for evaluat

## 星数曲线

```mermaid
xychart-beta
    title "neo4j-labs/text2cypher 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-11-28", "2026-11-29", "2026-12-07"]
    y-axis "stars" 244 --> 247
    line [245, 246, 245, 246, 246]
```

2026-11-07 245 → 2026-12-07 246（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-23 · 置信度 high · 依据 README sha `3f66de1eaaa9` · [字段定义](../../DATASET.md)*
