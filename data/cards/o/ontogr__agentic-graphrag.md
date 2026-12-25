# ontogr/agentic-graphrag

⭐ 211 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ontogr/agentic-graphrag) · [官网](https://ontogr.github.io/agentic-graphrag/) · 组织维护

**为 agent 构建企业知识、对话与决策关联图谱的框架**

开源 Python 框架，将企业文档、agent 对话历史与决策过程组织为一张图谱，每个决策回链到其依据的文档片段与任务事件，支持跨会话恢复任务与来源变更后的决策复核。提供引用校验、文档范围限制、增量更新与版本化、混合检索（关键词+向量+社区报告）、本体驱动抽取等机制。可通过 MCP server 供 Claude Code/Codex 等客户端使用，也可在 Python 中以库形式运行内置 agent；图存储支持内嵌 Relate 或 Neo4j/FalkorDB。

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

- 决策溯源：每个决策记录依据片段，源文档变更时标记待复核
- 本体驱动抽取：只返回 schema 声明的实体与关系类型，支持 OWL/RDFS、Pydantic、YAML、JSON 输入
- 混合检索：RRF 融合关键词与向量，支持二跳关系搜索与 GraphRAG 式全局搜索
- MCP server 接入 Claude Code/Codex，图存储含内嵌 Relate 与 Neo4j/FalkorDB 选项

## 适用场景

- 给 coding agent 一个可检索、可引用的项目知识图谱
- 让 agent 跨会话恢复任务并只重跑未完成步骤
- 对文档变更后的历史决策做复核管理

## 场景标签

`知识图谱` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Agentic GraphRAG is an open source framework that builds one graph connecting your enterprise knowledge to the conv
> L26: - **Local-first, pluggable LLMs and databases:** Through the MCP server, Claude Code, Codex, or another MCP client 
> L43: Build the graph from your own code, then ask the built-in agent a question and get an answer with numbered sources.

## 星数曲线

```mermaid
xychart-beta
    title "ontogr/agentic-graphrag 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 72 --> 223
    line [84, 110, 130, 146, 163, 175, 186, 201, 200, 199, 200, 203, 206, 207, 208, 209, 210, 211, 211]
```

2026-11-25 84 → 2026-12-25 211（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `88fd53b70405` · [字段定义](../../DATASET.md)*
