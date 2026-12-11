# sandesh-engineering/context-engine

⭐ 16 · TypeScript · 推送 2026-12-06 · [GitHub](https://github.com/sandesh-engineering/context-engine) · 组织维护

**自托管 RAG 知识问答系统：内部 PDF 提问并溯源引用**

自托管的组织内部知识系统：用户上传 PDF，系统经 S3、SQS 队列（outbox 模式、死信队列）解析分块，用本地嵌入模型（Ollama）向量化并存入 PostgreSQL + pgvector；提问时向量检索相关块，本地 LLM 仅基于这些块生成流式回答并附引用，可点击打开原 PDF 对应页；无相关证据时明确回答不知道。通过 Docker Compose 在单台主机运行，用 Terraform 管理 AWS 资源。V1 不含登录、权限、限流、TLS、OCR，仅支持文本型 PDF（上限 100 MB / 2000 页）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上传即问答：PDF 分块、本地嵌入、带页码引用的流式回答
- 可靠摄取管线：outbox + SQS + 死信队列 + 断点续跑
- 模型可替换：嵌入、LLM、reranker 均在接口之后
- 可观测：OpenTelemetry/Jaeger 追踪、Prometheus 指标、结构化日志

## 适用场景

- 把内部手册和规格文档变成可提问的知识库
- 团队新人快速查找分散在各文档中的答案
- 文档不出内网的前提下替代公有 AI 聊天机器人做问答

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Upload your internal PDFs once, then ask questions in plain language and get answers with links back to the exact so
> L10: - **What:** A self-hosted RAG system. It streams PDFs into S3, splits them into chunks, embeds them with a local mo
> L63: - **Answer:** The best chunks go to a local LLM with instructions to answer only from them. The reply streams to th

## 星数曲线

```mermaid
xychart-beta
    title "sandesh-engineering/context-engine 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-09 16 → 2026-12-11 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4b1560d426c8` · [字段定义](../../DATASET.md)*
