# mshojaei77/PocketRAG

⭐ 41 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mshojaei77/PocketRAG) · 个人维护

**本地 PDF 问答工具：嵌入、检索与本地模型生成答案**

PocketRAG 是一个精简的 Python 参考实现，覆盖本地文档 RAG 的完整流程：读取文本层 PDF、切分为重叠块并通过 Ollama 嵌入、用 FAISS 索引检索（支持复用缓存的嵌入）、再由本地 Ollama 模型生成答案。设计为本地 Ollama 使用，非云服务；不提供页码引用核验、OCR、交互式聊天界面或混合检索。项目原名 ollama_rag，MIT 许可。README 声明文档基于源码树整理，安装步骤未经新运行时测试；并警示旧实现允许危险的 FAISS 反序列化，不可加载不可信索引文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 PDF 摄取、切块、FAISS 索引检索到答案生成的完整流程
- 嵌入可缓存复用（embeddings/ 目录）
- 默认嵌入模型 nomic-embed-text、生成模型 gemma3:1b，配置集中在 RAGConfig
- 纯本地运行，不提供云服务路径（除非自行改端点）

## 适用场景

- 在本地机器上对授权的 PDF 知识库提问
- 作为最小化 RAG 实现参考阅读与修改
- 对文档块做嵌入索引并在多次查询间复用缓存

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: PocketRAG is a small Python reference implementation of retrieval-augmented generation for local documents. Unlike 
> L18: - Generate an answer using a local Ollama model.
> L65: The current prototype is designed for local Ollama use, not a cloud service. It does not provide verified page cita

## 星数曲线

```mermaid
xychart-beta
    title "mshojaei77/PocketRAG 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2027-01-01 41 → 2027-01-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `97fd7e2c8174` · [字段定义](../../DATASET.md)*
