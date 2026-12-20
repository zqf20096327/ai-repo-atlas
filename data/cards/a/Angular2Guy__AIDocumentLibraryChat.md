# Angular2Guy/AIDocumentLibraryChat

⭐ 31 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Angular2Guy/AIDocumentLibraryChat) · 个人维护

**演示如何用 Spring AI + Ollama 与文档库对话的示例项目**

Spring Boot + Angular 的演示工程：上传文档后由 AI 生成嵌入并存入 Postgresql（vector/hstore 扩展），聊天时将问题转为嵌入查询向量库取最近文档，基于文档内容生成带来源链接的回答。还演示图片库自然语言搜索（LLava 生成描述）、关系库问题转 SQL、OpenLibrary function calling、生成测试类代码、书籍摘要生成与 Jev 模型文本分类，并包含 Mcp Client/Server 示例。可通过 Gradle 属性与 ollama profile 切换为本地模型，附带 Helm/minikube 部署与 C4 架构图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档 RAG 问答：嵌入检索最近文档并附来源链接
- 支持 Ollama 本地运行模型（LLava/falcon/sqlcoder/mixtral 等），可用 GPU 或 CPU
- 包含 Mcp Client/Server、SQL 生成、测试代码生成、书籍摘要、文本分类等示例
- 提供 Helm chart 的 Kubernetes (minikube) 部署与 Postgresql Docker 启动脚本

## 适用场景

- 学习如何用 Spring AI 接入 OpenAI 或 Ollama 实现文档 RAG
- 参考如何在本地对图片库做自然语言搜索
- 了解 Spring AI 的 function calling 与 Mcp Client/Server 用法
- 搭建基于向量数据库的文档问答原型

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: This is a project to show howto use SpringAI 2.0.0+ to chat with the documents in a library. Document can be upload
> L12: The project uses Spring Boot with Spring AI to access OpenAI and the vector database. The Postgresql DB is used wit
> L15: Ollama is used to use locally run AI/LLM models. Ollama can be installed or run as a Docker image in a local machin

## 星数曲线

```mermaid
xychart-beta
    title "Angular2Guy/AIDocumentLibraryChat 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-21 31 → 2026-12-20 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e626b175ba75` · [字段定义](../../DATASET.md)*
