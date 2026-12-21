# mindlesslyr/supportops-ai

⭐ 3 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mindlesslyr/supportops-ai) · 个人维护

**本地优先的客服支持自动化 API：文档摄取、RAG 检索与人工审核路由**

基于 FastAPI 的客服支持自动化 API，提供文档摄取、Qdrant 向量检索、带引用的有据回答、反馈机制与带 HMAC 签名和幂等键的 webhook。Webhook 可将工单标记为 human_review 并经 n8n 工作流转发，但工作流本身不创建审核工单。嵌入后端支持离线 hash 与本地 FastEmbed 两种模式，回答生成默认本地 context 模式、可选 OpenAI。提供 Docker Compose 开发栈、答案/检索评估脚本及漏洞扫描流水线。作者声明这是 MVP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文档摄取 + Qdrant 检索，回答附 kb:// 引用
- 幂等键与 HMAC-SHA256 签名的 webhook，支持崩溃恢复流程
- hash 与 FastEmbed 两种嵌入后端，默认路径无需 Docker 与付费 API key
- 内置答案/检索评估脚本（hit rate、recall@k、MRR）

## 适用场景

- 为客服知识库搭建本地优先的问答与工单自动化 API
- 用幂等与签名 webhook 接入外部系统并可靠重试
- 对 RAG 管线做回归式检索与答案评估

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: A local-first support automation MVP for document ingestion, Qdrant retrieval, grounded answers, feedback, and signe
> L139: - `ANSWER_PROVIDER=context|openai`; OpenAI mode fails at startup without `OPENAI_API_KEY`.
> L154: This runs synthetic tickets against an isolated copy of the app. It checks webhook routing and prints the answers 

## 星数曲线

```mermaid
xychart-beta
    title "mindlesslyr/supportops-ai 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `913d0baa3ef7` · [字段定义](../../DATASET.md)*
