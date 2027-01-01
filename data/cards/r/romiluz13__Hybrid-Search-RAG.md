# romiluz13/Hybrid-Search-RAG

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/romiluz13/Hybrid-Search-RAG) · 个人维护

**基于 MongoDB 的混合检索 RAG Python 包：文本/向量/图/记忆一库**

将文本、向量、图谱、对话与记忆存于同一个 MongoDB 数据库，由 MongoDB 生成嵌入、合并检索并遍历图谱，数据无需在多个存储间复制。提供 pip 安装的 Python 包与 CLI：可摄入文档、检索并提问，`hybridrag serve` 启动 REST API 与带引用高亮的网页，`hybridrag mcp` 以 MCP 服务器形式供任意 MCP 客户端读取知识库与回忆。嵌入默认依赖 Voyage AI key；回答需另配 Claude 或任意 OpenAI 兼容端点。要求 MongoDB 8.0+（Atlas）或 8.2+（自托管）、Python 3.12+ 与 Docker。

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

- 文本、向量、图谱与 agent 记忆同存一个 MongoDB，检索与图遍历在库内完成
- 混合检索与纯向量检索的 nDCG@10 基准数据及可复现脚本 evals/benchmark.py
- MCP 服务器模式：任意 MCP 客户端可检索、读上下文、跟随关系、回忆记忆，默认只读
- 引用校验：检查答案中每条引用是否指向真实来源并剔除编造项

## 适用场景

- 为技术文档/故障排查资料搭建带引用来源的知识库问答
- 给 agent 提供可检索的知识库与长期记忆（MCP 接入）
- 在多租户环境下按字段隔离检索范围
- 在自有问题上运行 hybridrag eval 评估检索质量

## 场景标签

`RAG` `文档问答` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Hybrid search, knowledge bases and agent memory on MongoDB, in one small Python package.**
> L9: Your text, vectors, graph, conversations and memories live in one database. MongoDB creates the embeddings, merges t
> L55: claude mcp add hybridrag -- hybridrag mcp

## 星数曲线

```mermaid
xychart-beta
    title "romiluz13/Hybrid-Search-RAG 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-26 68 → 2027-01-01 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `057f72b28519` · [字段定义](../../DATASET.md)*
