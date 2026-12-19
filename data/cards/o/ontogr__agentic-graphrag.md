# ontogr/agentic-graphrag

⭐ 209 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ontogr/agentic-graphrag) · [官网](https://ontogr.github.io/agentic-graphrag/) · 组织维护

**将企业知识与 agent 对话、决策轨迹连成图的 GraphRAG 框架**

开源 Python 框架，用一张图把企业文档知识、agent 的会话历史与决策记录连接起来：每次决策回链到其依据的文本片段与任务事件，来源变更时决策被标记待复核。机制包括引用与溯源检查、决策轨迹、跨会话任务恢复、本体驱动的受限抽取（模型不得自创类型）、结构感知分块（Docling 解析）、增量更新与版本化、混合检索与 Leiden 社区全局搜索。图默认存于内嵌 Relate 数据库，无需服务器；LLM 可经 MCP 客户端代理或直连 OpenAI 兼容端点。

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

- 决策轨迹：每次决策记录依据并回链片段与任务事件，来源变更触发复核
- 本体驱动抽取：仅返回 schema 声明的实体与关系类型
- 混合检索：关键词+向量 RRF 融合，可选 cross-encoder 重排与 Leiden 社区全局搜索
- MCP server 支持 Claude Code/Codex 等客户端，图可存 Relate/Neo4j/FalkorDB

## 适用场景

- 让编码 agent 给项目文档建图并检索引用
- 跨会话恢复 agent 任务并检索先前的决策及证据
- 企业知识库按自定义本体抽取实体关系并支持增量更新

## 场景标签

`RAG` `知识图谱` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Agentic GraphRAG is an open source framework that builds one graph connecting your enterprise knowledge to the conv
> L26: - **Local-first, pluggable LLMs and databases:** Through the MCP server, Claude Code, Codex, or another MCP client 

## 星数曲线

```mermaid
xychart-beta
    title "ontogr/agentic-graphrag 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 24 --> 225
    line [40, 48, 63, 72, 82, 84, 110, 130, 146, 163, 175, 186, 201, 200, 199, 200, 203, 206, 207, 208, 209, 209]
```

2026-11-19 40 → 2026-12-19 209（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e5638390ffdf` · [字段定义](../../DATASET.md)*
