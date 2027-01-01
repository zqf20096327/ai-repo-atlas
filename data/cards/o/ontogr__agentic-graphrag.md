# ontogr/agentic-graphrag

⭐ 213 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ontogr/agentic-graphrag) · [官网](https://ontogr.github.io/agentic-graphrag/) · 组织维护

**面向 agent 的企业知识图谱框架：连接文档、对话与决策轨迹**

开源 Python 框架，将企业文档、agent 对话历史与决策记录存入同一张图：每次决策回链到其依据的文档片段与任务事件，来源变更时决策被标记待复审。关键机制包括本体驱动的受限抽取（模型不可新增类型）、结构感知分块（Docling）、混合检索（关键词+向量+Leiden 社区摘要）、实体消歧链接化存储、增量更新与版本化。图默认存于嵌入式 Relate 数据库，无需启动服务器，也可切换 Neo4j/FalkorDB；通过 MCP 服务供 Claude Code/Codex 调用，或以 Python 库使用。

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

- 决策溯源：决策回链到片段与事件，来源变更自动标记复审
- 本体驱动抽取，仅返回 schema 声明的实体与关系类型
- 混合检索：RRF 融合关键词与向量，可选交叉编码器重排
- 嵌入式 Relate 图数据库本地运行，无需数据库服务器

## 适用场景

- 让 coding agent 检索项目文档并引用所读片段
- agent 跨会话恢复任务并复用先前决策及其证据
- 以自有本体构建企业知识图谱并保持增量更新

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `efbe2a91de00` · [字段定义](../../DATASET.md)*
