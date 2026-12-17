# ontogr/agentic-graphrag

⭐ 209 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/ontogr/agentic-graphrag) · [官网](https://ontogr.github.io/agentic-graphrag/) · 个人维护

**连接企业知识、对话历史与决策轨迹的 GraphRAG 框架**

开源 Python 框架，把企业文档、agent 对话与决策记录构建为一张图谱：每个决策回链到支撑它的段落与任务事件，来源变更时决策标记待复核。机制包括本体驱动的抽取（模型只能返回 schema 声明的类型）、结构感知分块、混合检索（关键词+向量+Leiden 社区报告）、实体消歧与增量版本化更新。通过 MCP server 供 Claude Code/Codex 使用，或从 Python 调用内置 agent；图存储于内嵌 Relate 数据库，无需启动数据库服务。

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

- 每个决策携带 rationale 并回链支撑段落，来源变更自动标记复核
- 本体驱动抽取：OWL/RDFS、Pydantic、YAML/JSON 输入，导出 JSON-LD/SHACL
- 混合检索：RRF 融合关键词与向量，支持两跳关系搜索与 GraphRAG 全局搜索
- MCP server 接入 Claude Code/Codex，或本地 GLiNER+本地嵌入离线抽取

## 适用场景

- 让编码 agent 索引项目文档并带编号来源回答问题
- agent 跨会话恢复任务并检索此前决策及其证据
- 企业知识库需要本体约束的实体关系抽取
- 文档增量更新且旧引用仍可追溯的场景

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L16: Agentic GraphRAG is an open source framework that builds one graph connecting your enterprise knowledge to the conv
> L26: - **Local-first, pluggable LLMs and databases:** Through the MCP server, Claude Code, Codex, or another MCP client 

## 星数曲线

```mermaid
xychart-beta
    title "ontogr/agentic-graphrag 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 22 --> 226
    line [39, 40, 48, 63, 72, 82, 84, 110, 130, 146, 163, 175, 186, 201, 200, 199, 200, 203, 206, 207, 208, 209]
```

2026-11-17 39 → 2026-12-17 209（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6e321435ae8f` · [字段定义](../../DATASET.md)*
