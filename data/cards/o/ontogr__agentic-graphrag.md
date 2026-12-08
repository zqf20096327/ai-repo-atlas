# ontogr/agentic-graphrag

⭐ 200 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/ontogr/agentic-graphrag) · [官网](https://ontogr.github.io/agentic-graphrag/) · 个人维护

**为企业知识、对话与决策记录构建可溯源图谱的 GraphRAG 框架**

开源 Python 框架：将企业文档、agent 对话历史与决策轨迹存入同一张图，每条决策回链到其依据的文段与任务事件。核心机制包括引文与出处校验（citation check 标记未读取的来源）、决策变更复审、跨会话任务恢复、本体驱动的受控抽取与实体去重。图存储默认用内嵌 Relate 数据库（无需服务器），可选 Neo4j/FalkorDB；通过 MCP 服务器供 Claude Code、Codex 等客户端使用，也提供 Python API。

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

- 每条 passage 保留来源与位置，citation check 标记未读取的引用
- 决策轨迹：来源变更时标记待复审并退出先例搜索
- 本体驱动抽取，支持 OWL/RDFS、Pydantic、YAML/JSON 等格式
- 增量更新与版本化：单文档增改不重建图，旧证据 id 保留标 superseded

## 适用场景

- 让编码 agent 引用项目文档中的具体段落作答
- agent 跨会话恢复未完成任务并检索先前的决策及其证据
- 以自有本体约束抽取出的实体与关系类型
- 文档更新后自动标记受影响的决策供人工复审

## 场景标签

`RAG` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Agentic GraphRAG is an open source framework that builds one graph connecting your enterprise knowledge to the conv
> L26: - **Local-first, pluggable LLMs and databases:** Through the MCP server, Claude Code, Codex, or another MCP client 

## 星数曲线

```mermaid
xychart-beta
    title "ontogr/agentic-graphrag 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 21 --> 217
    line [37, 39, 40, 48, 63, 72, 82, 84, 110, 130, 146, 163, 175, 186, 201, 200, 199, 200, 200]
```

2026-11-08 37 → 2026-12-08 200（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a7e8d08edd78` · [字段定义](../../DATASET.md)*
