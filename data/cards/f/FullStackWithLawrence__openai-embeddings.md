# FullStackWithLawrence/openai-embeddings

⭐ 19 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/FullStackWithLawrence/openai-embeddings) · [官网](https://www.youtube.com/@FullStackWithLawrence) · 个人维护

**演示 OpenAI 嵌入 + Pinecone 混合检索 RAG 的示例项目**

以 Python 编写的混合检索与增强生成示例工程：将 PDF 文档经 OpenAI API 生成嵌入向量并写入 Pinecone 向量数据库，由 LangChain 管理，检索相关文档后并入 chatGPT 提示词。演示系统提示词、提示词模板、LangChain 项目结构、PDF 加载、Pinecone 增删查与 RAG 流程，另演示用 Pydantic 管理项目配置及 .env 存放 API 密钥。采用 git clone + make init 安装，需 OpenAI、Pinecone 两个 API key，Python 3.12 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令行 PDF 加载器：提取文本、向量化并写入 Pinecone 点积索引
- 控制组（无嵌入）与嵌入组回答对比的 RAG 演示流程
- LangChain 作为统一框架接入，替代厂商专用 PyPI 包
- Pydantic 管理配置与 .env 密钥安全存放的实践示例

## 适用场景

- 学习如何用 LangChain + Pinecone 搭建文档问答 RAG 流程
- 为自己的课程讲义 PDF 构建基于检索的回答
- 参考项目里 Pydantic 配置管理与密钥安全的组织方式

## 场景标签

`RAG` `文档问答` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L18: A Hybrid Search and Augmented Generation prompting solution using Python OpenAI API Embeddings persisted to a Pinec
> L20: - **System Prompting**. How do use the system prompt to modify LLM text completion behavior.
> L26: - **Retrieval Augmented Generation (RAG)**. A chatGPT prompt based on a hybrid search retriever that locates releva

## 星数曲线

```mermaid
xychart-beta
    title "FullStackWithLawrence/openai-embeddings 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-24 19 → 2026-12-23 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `8ae8889f9b8d` · [字段定义](../../DATASET.md)*
