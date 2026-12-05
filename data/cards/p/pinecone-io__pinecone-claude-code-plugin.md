# pinecone-io/pinecone-claude-code-plugin

⭐ 69 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/pinecone-io/pinecone-claude-code-plugin) · 组织维护

**面向 Claude Code 用户的 Pinecone 向量数据库插件**

将 Pinecone 向量数据库能力接入 Claude Code 的官方插件：通过 Pinecone MCP Server 提供索引创建、列出、搜索、文档写入与重排等工具，包含语义搜索、全文搜索（BM25+稠密/稀疏向量）、Pinecone Assistant 文档问答等斜杠命令技能。安装需 Claude Code 插件命令、PINECONE_API_KEY；Assistant 命令需 uv，MCP server 经 npx 运行需 Node.js；/query 仅支持 Pinecone 托管嵌入的集成索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置完整 Pinecone MCP Server，提供 list-indexes、search-records、rerank-documents 等 10 个工具
- /pinecone:assistant 技能覆盖 Assistant 创建、上传、同步、对话与上下文检索
- 全文搜索工作流支持 BM25、dense/sparse 向量打分与短语过滤的混合查询
- 支持用户/项目/本地三种安装作用域

## 适用场景

- 在 Claude Code 中用自然语言查询 Pinecone 向量索引
- 为文档问答搭建带引用的 Pinecone Assistant
- 在开发流程中创建索引、写入文档并执行混合检索

## 场景标签

`文档问答` `语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: A lightweight plugin that integrates Pinecone vector database capabilities directly into Claude Code, enabling seman
> L8: - **Pinecone MCP Server** – Full integration with the Pinecone Model Context Protocol server for index creation, lis
> L176: 1. Ensure you have Node.js installed (the MCP server runs via `npx`)

## 星数曲线

```mermaid
xychart-beta
    title "pinecone-io/pinecone-claude-code-plugin 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-02", "2026-12-05"]
    y-axis "stars" 67 --> 70
    line [69, 68, 69, 69]
```

2026-11-02 69 → 2026-12-05 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f10af0fd2253` · [字段定义](../../DATASET.md)*
