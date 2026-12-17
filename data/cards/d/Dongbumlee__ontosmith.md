# Dongbumlee/ontosmith

⭐ 324 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Dongbumlee/ontosmith) · [官网](https://dongbumlee.github.io/ontosmith/) · 个人维护

**从文档构建受治理知识图谱的本体驱动工具，每条事实可溯源**

以本体为起点的知识图谱构建流水线：用户先设计（或导入）扁平抽取契约式的 schema 并经人工批准，再由分阶段批处理管线在 schema 下建图——廉价模型提出候选三元组，Jev 决策模型对照证据判定是否写入，每条写入的三元组携带证据片段与溯源。图存于 Neo4j（5.x，Community 版即可），建前计价、花销入账。配套语料画像、验证核、检索服务（search/示例 API/MCP server）与四个领域 pack。要求 Linux（Windows 走 WSL2）、Python ≥3.11，步骤 1–2 无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提出/判定分离的建图管线，每条三元组携带证据片段与溯源
- 本体作为数据打包（pack），sha256 锁定，仅在人工批准后产出
- 构建前计价、花销台账与可选 USD 止损线
- 检索服务三种出口：CLI search、示例 API、MCP server

## 适用场景

- 把合同、文档语料构建成可审计的知识图谱
- 构建后为搜索和 AI agent 提供图谱检索问答
- 为自有领域设计或导入本体 schema
- 对自己语料先行画像评估是否适合建图

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L23: happens to extract. OntoSmith starts from the ontology:
> L26: the graph is then built *under* that schema by a pipeline
> L30: Jev decision model decide what is true enough to write.

## 星数曲线

```mermaid
xychart-beta
    title "Dongbumlee/ontosmith 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 287 --> 324
    line [290, 292, 294, 297, 299, 300, 301, 302, 305, 306, 308, 310, 312, 316, 318, 319, 320, 321, 321]
```

2026-11-18 290 → 2026-12-17 321（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fd67e97ff58a` · [字段定义](../../DATASET.md)*
