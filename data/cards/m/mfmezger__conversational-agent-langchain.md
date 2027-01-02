# mfmezger/conversational-agent-langchain

⭐ 255 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mfmezger/conversational-agent-langchain) · 个人维护

**基于 LangChain 的对话式 RAG 后端：文档语义检索与问答**

以 FastAPI 实现的 REST 后端，支持文档嵌入上传、语义检索、基于文档的问答与混合检索（Qdrant BM25 FastEmbed），并提供 Streamlit 前端。模型接入统一通过 LiteLLM 转接多提供商；重排序支持 Cohere 与本地 FlashRank；可观测性使用 Phoenix 追踪。部署以 docker compose 一键启动全套服务，后端亦可 uv 运行。限制：OpenAI 兼容端点仅支持文本、无工具调用与多模态，上传无身份鉴权，需在 API 前自行限制访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 子集（/v1/chat/completions 与 /v1/responses，含 SSE 流式）
- 重排序可配置 Cohere 云端或 FlashRank 本地（默认关闭）
- Phoenix 追踪监控 RAG 管道执行与检索文档检查
- 文档按文件名管理，支持 replace=true 版本替换与失败回退

## 适用场景

- 把私有文档接入后做语义检索问答
- 给现有应用暴露 OpenAI 兼容的 RAG 接口
- 本地运行 Qdrant 保持数据不出域
- 搭建带追踪与重排序的 RAG 原型

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: This is a Rest-Backend for a Conversational Agent, that allows you to embed Documents, search for them using Semanti
> L53: This project is a conversational rag agent that uses Google Gemini Large Language Models to generate responses to u
> L85: - Provides a REST API built with FastAPI for easy integration with other applications.

## 星数曲线

```mermaid
xychart-beta
    title "mfmezger/conversational-agent-langchain 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-20", "2027-01-02"]
    y-axis "stars" 254 --> 257
    line [256, 255, 255]
```

2026-12-04 256 → 2027-01-02 255（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `72ee2babec83` · [字段定义](../../DATASET.md)*
