# ontogr/agentic-graphrag

⭐ 213 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ontogr/agentic-graphrag) · [官网](https://ontogr.github.io/agentic-graphrag/) · 组织维护

**企业知识与 agent 决策链合一的 GraphRAG 框架**

开源 Python 框架，用一张图连接企业知识、agent 会话历史与决策轨迹：每个决策回链到其依据的文档片段与任务事件，来源变更时决策被标记待复核。机制包括引用与溯源检查、本体驱动的受限抽取（模型不得增删类型）、结构感知切块（Docling 解析）、关键词/向量混合检索与 GraphRAG 全局搜索、增量更新与版本化、无服务器内嵌图库 Relate 或 Neo4j/FalkorDB 后端。可通过 MCP 供 Claude Code/Codex 使用，也可从 Python 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策轨迹：决策回链片段与事件，来源变更触发复核
- 本体驱动抽取：仅返回 schema 声明的实体与关系类型
- 混合检索：RRF 融合关键词/向量，Leiden 社区报告做全局搜索
- MCP server 接入 Claude Code/Codex，内嵌 Relate 图库免服务器

## 适用场景

- 让编码 agent 检索项目文档并引用读过的原文片段
- 跨会话恢复 agent 任务，只重跑未完成步骤
- 企业知识图谱上做带引用出处的问答
- 文档更新后追踪哪些既有决策需要重新确认

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L16: Agentic GraphRAG is an open source framework that builds one graph connecting your enterprise knowledge to the conv
> L26: - **Local-first, pluggable LLMs and databases:** Through the MCP server, Claude Code, Codex, or another MCP client 

## 星数曲线

```mermaid
xychart-beta
    title "ontogr/agentic-graphrag 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 172 --> 216
    line [175, 186, 201, 200, 199, 200, 203, 206, 207, 208, 209, 210, 211, 212, 213]
```

2026-12-02 175 → 2027-01-01 213（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e98de4a50f18` · [字段定义](../../DATASET.md)*
