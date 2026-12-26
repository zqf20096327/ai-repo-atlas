# guithepc/rag-acelera

⭐ 4 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/guithepc/rag-acelera) · [官网](https://chat.aceleradev.com.br) · 组织维护

**课程销售场景的 RAG 问答系统，含检索与幻觉评测**

面向 Acelera Dev 课程潜在学员的聊天应用：基于 pgvector 的混合检索（向量 + Postgres 全文，权重 0.1 融合），检索片段连同缓存提示送入 Claude 生成答案，流式 SSE 输出，按 IP 限流并设每日花费上限。仓库同时提供可测量的评测工具：检索策略的 recall@k/MRR 对比、多生成器基准、逐条断言核对引用的幻觉检查，以及记录 token、成本、延迟的使用日志与 /admin 用量面板。课程内容不在仓库内，需通过 CONTENT_DIR 指向私有目录。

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

- pgvector 向量检索与 Postgres 全文融合的混合搜索（文本权重 0.1）
- 内置评测脚本：检索 recall@k/MRR、多模型基准、引用逐条核对的幻觉检查
- 提示固定部分标记缓存，价格与条款只来自固定提示而非检索
- 按 IP 限流、每日花费上限与 /admin 用量漏斗面板

## 适用场景

- 为课程或产品搭建回答售前咨询的 RAG 聊天机器人
- 对比不同检索策略与生成模型的召回率和成本
- 逐条核验 LLM 回答是否有原文支撑

## 场景标签

`聊天机器人` `RAG` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L5: A ChatGPT-style chat that answers questions from people considering Acelera Dev and helps them decide whether the co
> L9: Under the hood it is **RAG** (Retrieval-Augmented Generation): each question retrieves the right passages from a vec
> L96: Python 3.13 · FastAPI (SSE streaming) · Claude Sonnet 5.5 · OpenAI embeddings · Postgres 17 + pgvector · psycopg 3 

## 星数曲线

```mermaid
xychart-beta
    title "guithepc/rag-acelera 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `01ce7616ca9d` · [字段定义](../../DATASET.md)*
