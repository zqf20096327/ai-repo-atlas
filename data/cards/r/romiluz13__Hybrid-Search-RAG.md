# romiluz13/Hybrid-Search-RAG

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/romiluz13/Hybrid-Search-RAG) · 个人维护

**基于 MongoDB 的混合检索 RAG 与 agent 记忆 Python 包**

将文本、向量、图、对话与记忆存于同一 MongoDB 数据库，由 MongoDB 完成嵌入生成、混合检索与图遍历，代码无需在多个存储间复制数据。提供 CLI（ask/serve/eval/setup）、Python API 与 MCP 服务端，供 agent 客户端检索知识库与读取记忆；回答带高亮引用并校验引用真实性，支持多租户过滤与原子化 ingest。需 Python 3.12+、Docker 与 Voyage AI 密钥；生成答案需另配 Claude 或 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/向量/图/对话/记忆统一存于单一 MongoDB
- 混合检索（text + vector + graph），发布 nDCG@10 基准数据
- 引用校验：剔除模型编造的引用
- MCP 服务端供任意 MCP 客户端只读检索

## 适用场景

- 为内部知识库搭建带引用溯源的问答系统
- 给 Claude 等 agent 挂载可检索的知识库与长期记忆
- 在多租户场景下做隔离的混合检索

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Hybrid search, knowledge bases and agent memory on MongoDB, in one small Python package.**
> L27: Add a model to get answers. Use Claude with `ANTHROPIC_API_KEY`, or any OpenAI-compatible endpoint, including a loc
> L58: Any MCP client can search the knowledge base, read around a passage, follow relations and recall memories. It can o

## 星数曲线

```mermaid
xychart-beta
    title "romiluz13/Hybrid-Search-RAG 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-26 68 → 2026-12-27 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `422dc8352e85` · [字段定义](../../DATASET.md)*
