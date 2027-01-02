# Dongbumlee/ontosmith

⭐ 375 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Dongbumlee/ontosmith) · [官网](https://dongbumlee.github.io/ontosmith/) · 个人维护

**本体驱动的知识图谱构建工具：从文档生成可溯源图谱**

OntoSmith 是一个从文档语料构建受治理知识图谱的 Python 工具：先由人审定扁平抽取契约（实体与关系类型清单），再由分阶段流水线在其下构建图谱——模型提议候选事实，Jev 决策模型与确定性门控逐条裁决写入，每个三元组携带证据片段与溯源。构建需 LLM 连接与 Neo4j 5.x；检索、校验、语料画像等步骤无需 API key。提供 CLI（profile/ontology/batch/search/serve/mcp）、四个领域 pack 与验证核。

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

- 先设计本体再建图的流水线：提议与裁决分离，事实逐条门控
- 每个写入三元组携带证据片段与 provenance，可 replay 复核
- 构建前按计数投影定价，账本记录花费，可设美元止损线
- 提供 search/serve/MCP 等服务面：混合检索（向量+词法+图遍历）与只读 MCP 工具

## 适用场景

- 把合同、文本语料转成带证据链的知识图谱
- 为 GraphRAG 场景提供可审计的图谱底座
- 通过 MCP 让 AI 调用者只读查询已构建图谱
- 导入已有本体并按其抽取领域图谱

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: **An ontology-driven knowledge-graph builder: design the
> L27: that separates proposing from judging. Models propose
> L64: into a governed, evidence-carrying graph that search

## 星数曲线

```mermaid
xychart-beta
    title "Dongbumlee/ontosmith 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 299 --> 380
    line [305, 306, 308, 310, 312, 316, 318, 319, 320, 321, 324, 325, 326, 327, 328, 335, 370, 372, 374, 374]
```

2026-12-04 305 → 2027-01-02 374（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1f831d83bfab` · [字段定义](../../DATASET.md)*
