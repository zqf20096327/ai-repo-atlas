# TheDataStation/pneuma

⭐ 34 · Python · MIT · 推送 2026-10-31 · [GitHub](https://github.com/TheDataStation/pneuma) · [官网](https://thedatastation.github.io/pneuma/) · 组织维护

**表格数据的 LLM 数据发现系统：自然语言检索相关表**

Pneuma 是一个面向表格数据的数据发现系统：用户输入自然语言问题，系统在已索引的表集合中检索并返回最相关的表。检索同时利用内容（列与行）和上下文（元数据）进行匹配，需先用 LLM 与嵌入模型对数据注册建索引。可用 OpenAI API token 或本地 GPU（至少 20 GB VRAM）运行，提供 Python 包、CLI 和 Colab 快速体验。推荐 Miniconda 环境并安装 CUDA Toolkit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言查询检索表格数据集，内容+上下文双路匹配
- 数据注册→索引→查询的完整工作流，附 quickstart notebook
- 支持 OpenAI API 或本地 GPU（≥20GB VRAM）两种运行方式
- 提供 PyPI 包与 CLI

## 适用场景

- 在海量表集合中用自然语言找到所需数据表
- 为数据湖/数据目录构建基于语义的表检索
- 通过 Colab 快速试用无需本地安装

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: `Pneuma` is an LLM-powered data discovery system for tabular data. Given a natural language query, `Pneuma` searches
> L13: If you would like to try `Pneuma` without installation, you can use our Colab notebook. For local installation, you

## 星数曲线

```mermaid
xychart-beta
    title "TheDataStation/pneuma 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-12 34 → 2026-12-11 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e4623d8fbfd5` · [字段定义](../../DATASET.md)*
