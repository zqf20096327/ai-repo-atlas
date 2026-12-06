# Omar-khecharem/OmarLabs

⭐ 3 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Omar-khecharem/OmarLabs) · 个人维护

**上传 PDF 并用 Gemini Agent 问答的个人 RAG 助手**

基于 Node.js/Express 后端与 React 前端构建的 agentic RAG 应用：用户上传 PDF 后，流程依次为 PDFLoader 读取、RecursiveCharacterTextSplitter 切分（chunk 1000/overlap 200）、llama-text-embed-v2 生成向量、PineconeStore 存储，问答时由 agent 决定是否调用检索工具并生成回答，支持对话记忆。需自备 Google AI Studio 与 Pinecone 账号及 API key，LangSmith 可选用于追踪执行。README 为法语安装指南，无 Docker，需手动创建 Pinecone 索引（1024 维 cosine）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 自主决定是否调用检索工具的 agentic 流程
- PDF→切块→llama-text-embed-v2 嵌入→Pinecone 向量入库的完整 ingestion 管线
- 支持多轮对话记忆
- LangSmith 可选追踪 LLM 调用与 agent 执行步骤

## 适用场景

- 上传 PDF 后用自然语言提问获取文档内容
- 连续追问测试上下文关联问答
- 通过 LangSmith 观察 agent 工具调用与执行链路

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Application RAG agentique permettant d'importer des fichiers PDF et de poser des questions à leur sujet grâce à un a
> L215: 1. Charger le PDF avec `PDFLoader`.
> L232: 4. Vérifier que le LLM génère une réponse à partir du contexte récupéré.

## 星数曲线

```mermaid
xychart-beta
    title "Omar-khecharem/OmarLabs 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0c75929c7c22` · [字段定义](../../DATASET.md)*
