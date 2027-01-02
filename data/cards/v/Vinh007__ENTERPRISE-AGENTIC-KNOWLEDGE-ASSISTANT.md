# Vinh007/ENTERPRISE-AGENTIC-KNOWLEDGE-ASSISTANT

⭐ 4 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Vinh007/ENTERPRISE-AGENTIC-KNOWLEDGE-ASSISTANT) · [官网](https://www.agensi.io/skills/enterprise-agentic-rag) · 个人维护

**企业内网完全离线的 Agentic RAG 知识问答助手**

面向企业内部文档（PDF/DOCX/MD/TXT）的完全离线知识问答系统，运行在本地 Ollama llama3.2 模型上，声称零云端依赖以满足数据合规约束。检索采用两阶段混合方案：ChromaDB 密集检索 + BM25Okapi 关键词检索经 RRF 融合，再用 Cross-Encoder 重排，置信度低于 0.70 或来源文件缺失时提前退出并拒绝回答。提供 ReAct 工具循环（6 个确定性工具、7 类语义路由）、父子分块、SSE 流式 Web 界面、可观测性指标、文档上传/删除/重索引 API，以及 Docker Compose 一键部署和 166 个 pytest 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段混合检索：ChromaDB + BM25Okapi + RRF 融合 + Cross-Encoder 重排
- 低于 0.70 置信度触发 Early Exit，不调用 LLM 即拒绝不可靠来源
- 6 个确定性工具与 7 类语义意图路由，含 <5ms 快路径
- 提供 SSE 流式 Web SPA、可观测性指标（P50/P95/TTFT）与 Docker Compose 部署

## 适用场景

- 内网环境下对内部工程文档做问答与摘要
- 不能把文档发给云端 LLM API 的合规场景
- 跨文档对比与按项目元数据筛选检索
- 本地离线部署一套带引用溯源的知识助手

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: > **100% Pure Offline Agentic RAG & Autonomous Tool-Calling Assistant**
> L17: Internal enterprise engineering documents are often scattered across multiple formats (`PDF`, `DOCX`, `MD`, `TXT`) 
> L27:  - **Stage 2 (Reranking & Anti-Hallucination)**: Rescores candidates with a Cross-Encoder (`cross-encoder/ms-marco-

## 星数曲线

```mermaid
xychart-beta
    title "Vinh007/ENTERPRISE-AGENTIC-KNOWLEDGE-ASSISTANT 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e8531ca59881` · [字段定义](../../DATASET.md)*
