# Ambuj123-lab/agentic-rag-financial-parser

⭐ 112 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/Ambuj123-lab/agentic-rag-financial-parser) · [官网](https://agentic-rag-financial-parser.onrender.com/) · 个人维护

**面向个人用户的印度金融法律文档 Agentic RAG 问答应用**

11 节点 LangGraph 状态机驱动的 RAG 系统，解析并查询印度政府金融与法律文档（Union Budget、税法、PF/养老金、RBI KYC、宪法等）。查询依次经过意图分类、安全拦截、模糊问题澄清、向量检索（Jina 256 维 MRL 嵌入 + Pinecone）、生成、幻觉校验等节点。提供 FastAPI 后端与 React 前端，SSE 流式输出，支持 WhatsApp 机器人接入。主分支按 Render 512MB RAM 约束精简，v2 分支加入并行检索与 Cohere 重排。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 节点 LangGraph 状态机：分类、路由、澄清、检索、生成、幻觉校验
- 256 维 MRL 嵌入适配 512MB RAM 部署环境，14,662 条向量存于 Pinecone
- LlamaParse/PyMuPDF 混合 PDF 解析，索引 20+ 印度政府法案
- pybreaker 熔断 + Langfuse 追踪 + Redis 缓存与限流

## 适用场景

- 查询印度税法、养老金、KYC 等政府文档的具体条款
- 上传 PDF 并对其内容进行检索式问答
- 作为 Agentic RAG 架构的部署参考实现

## 场景标签

`RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L30: An **autonomous, 11-node Agentic RAG pipeline** that parses and queries complex Indian financial & legal documents 
> L32: Unlike traditional RAG (retrieve → generate), this system employs an **agentic flow** where each query passes throu
> L88:  FastAPI + Uvicorn

## 星数曲线

```mermaid
xychart-beta
    title "Ambuj123-lab/agentic-rag-financial-parser 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2027-01-01"]
    y-axis "stars" 110 --> 113
    line [111, 112, 112]
```

2026-11-24 111 → 2027-01-01 112（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7a21705be630` · [字段定义](../../DATASET.md)*
