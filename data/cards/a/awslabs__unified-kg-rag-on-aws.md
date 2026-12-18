# awslabs/unified-kg-rag-on-aws

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/awslabs/unified-kg-rag-on-aws) · 组织维护

**给团队的 AWS/本地知识图谱 RAG 框架，多方法可选、带引证**

awslabs 出品的知识图谱 RAG 框架：将多语言文档集构建为 Amazon Neptune/OpenSearch 上的知识图谱，经 Amazon Bedrock 生成带 [n] 引证的回答。一个共享索引上可选运行 GraphRAG、LightRAG、HippoRAG 2 与可选的 RAPTOR，检索融合 BM25、向量与图遍历。支持增量索引、种子图合并、MCP 服务器与本地 Web 控制台；无 AWS 账户可用 Ollama 在本机运行，本地嵌入存储仅限开发评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种方法（GraphRAG/LightRAG/HippoRAG 2/RAPTOR）共享同一索引，可按查询选择
- 混合检索：BM25+向量+图遍历，RRF 融合与 Bedrock 重排
- 增量索引：仅重建新增与变更文档，删除时最小化图更新
- 只读 MCP 服务器向 agent 暴露搜索/回答/图查询工具

## 适用场景

- 在自己 AWS 账户中搭建可溯源的知识图谱问答
- 对比不同图 RAG 方法的检索效果、成本与延迟
- 文档持续变更场景下维护最新索引
- 通过 MCP 让 agent 调用图谱搜索与回答

## 场景标签

`知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: **For** teams who want graph RAG (retrieval-augmented generation over a knowledge graph) in their own AWS account a
> L24: - **Use it from agents and a browser.** A read-only MCP server (`run-mcp-server`, the `mcp` extra) serves an index 

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/unified-kg-rag-on-aws 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 38 --> 50
    line [39, 40, 41, 42, 43, 44, 45, 47, 49, 48]
```

2026-11-19 39 → 2026-12-18 48（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b50c57a7c71a` · [字段定义](../../DATASET.md)*
