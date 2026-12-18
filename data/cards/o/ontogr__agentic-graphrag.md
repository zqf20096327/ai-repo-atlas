# ontogr/agentic-graphrag

⭐ 209 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ontogr/agentic-graphrag) · [官网](https://ontogr.github.io/agentic-graphrag/) · 个人维护

**把企业知识、对话与决策痕迹连成一张图的 GraphRAG 框架**

开源 Python 框架，将企业文档、agent 对话历史与决策记录存入同一张图；每条决策回链到支撑它的文档片段与任务事件，来源变更时标记复审。机制包括本体驱动抽取（OWL/RDFS、Pydantic、YAML 等格式）、结构感知分块（Docling）、混合检索（关键词+向量 RRF、Leiden 社区全局搜索）、实体消歧与增量更新。图可存于内嵌 Relate、Neo4j 或 FalkorDB，向量可存 Qdrant/Milvus/Weaviate；通过 MCP server 或内置 agent 使用。需 Python 3.11+。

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

- 决策溯源：每条决策回链片段与任务事件，来源变更触发复审
- 本体驱动抽取：模型只返回 schema 声明的类型，不自行添加
- 支持内嵌 Relate / Neo4j / FalkorDB 与 Qdrant/Milvus/Weaviate 向量库
- 通过 MCP server 接入 Claude Code、Codex 等 MCP 客户端

## 适用场景

- 给编码 agent 建立项目文档的可引用知识图
- 让 agent 跨会话恢复任务并检索早前决策及其证据
- 对企业文档做本体约束下的实体关系抽取与版本化更新

## 场景标签

`知识图谱` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Agentic GraphRAG is an open source framework that builds one graph connecting your enterprise knowledge to the conv
> L26: - **Local-first, pluggable LLMs and databases:** Through the MCP server, Claude Code, Codex, or another MCP client 

## 星数曲线

```mermaid
xychart-beta
    title "ontogr/agentic-graphrag 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 24 --> 225
    line [40, 48, 63, 72, 82, 84, 110, 130, 146, 163, 175, 186, 201, 200, 199, 200, 203, 206, 207, 208, 209, 209]
```

2026-11-18 40 → 2026-12-18 209（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6ce2e96d87c8` · [字段定义](../../DATASET.md)*
