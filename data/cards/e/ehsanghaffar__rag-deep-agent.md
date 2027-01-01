# ehsanghaffar/rag-deep-agent

⭐ 10 · Python · 推送 2026-10-03 · [GitHub](https://github.com/ehsanghaffar/rag-deep-agent) · 个人维护

**本地优先的 RAG API：索引网页并带引用回答问题**

FastAPI 实现的检索增强生成服务：抓取 HTTP(S) 网页、抽取文本并分块，用本地 sentence-transformers 嵌入存入 Chroma 持久向量库；提问时检索相近分块并返回带来源引用的答案，复杂问题可走 LangChain Deep Agents 多步工作流并返回执行轨迹。嵌入在本地计算，聊天补全需外部 OpenAI 兼容端点与 API key。无鉴权且允许跨域请求，仅建议在受信环境运行。附 CLI 命令与测试套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 sentence-transformers 嵌入 + Chroma 持久向量库
- 带来源 URL、相似度与片段的引用式回答
- Deep Agents 多步工作流，返回有序步骤轨迹
- 语义搜索端点可不调用聊天模型

## 适用场景

- 把一组网页索引成可问答的知识库
- 检索答案需要保留来源引用的场景
- 复杂问题需要多步检索与综合时走 agent 流程

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: A local-first retrieval-augmented generation (RAG) API for indexing web documents and answering questions from their
> L11: Embeddings are computed locally. Chat completions are sent to the configured OpenAI-compatible endpoint. The embedd

## 星数曲线

```mermaid
xychart-beta
    title "ehsanghaffar/rag-deep-agent 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `effe4d56beb4` · [字段定义](../../DATASET.md)*
