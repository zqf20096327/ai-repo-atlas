# chatvector-ai/chatvector-ai

⭐ 26 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/chatvector-ai/chatvector-ai) · 组织维护

**面向开发者的开源自托管 RAG 引擎：文档问答后端服务**

后端优先的 RAG 引擎，覆盖非结构化文档（PDF/文本/Markdown/HTML/DOCX）的摄取、切块、pgvector 向量存储与带引用的问答。以 FastAPI 服务形式部署，提供会话感知检索、可选混合搜索与重排序、后台摄取任务、Python/TypeScript SDK，另附 Next.js 参考前端演示。定位为可直接部署的服务而非框架或终端用户 SaaS。需 Docker 与 Node.js 环境，需配置 LLM/embedding 提供商凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档摄取、索引到带引用回答的完整 RAG 生命周期
- 可插拔 LLM/embedding 提供商（Gemini/OpenAI/Ollama/Claude/Voyage AI）
- 会话感知检索、可选混合搜索与重排序、实验性 GraphRAG
- Python 与 TypeScript SDK 及 HTTP API 集成

## 适用场景

- 搭建内部知识库问答系统
- 构建合同分析或研究助手类文档工具
- 试验切块、检索与提示策略

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L29: ChatVector provides a **clean, extensible backend foundation for RAG-based document intelligence**. It handles the 
> L40: The goal is to offer a **developer-focused RAG engine** you can deploy as a service and integrate via HTTP — not a 
> L46: |Aspect|**ChatVector (This Project)**|**General AI Framework (e.g., LangChain)**|

## 星数曲线

```mermaid
xychart-beta
    title "chatvector-ai/chatvector-ai 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-23 26 → 2026-12-22 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `79c1e9b30de5` · [字段定义](../../DATASET.md)*
