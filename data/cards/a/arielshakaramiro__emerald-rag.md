# arielshakaramiro/emerald-rag

⭐ 11 · Jupyter Notebook · MIT · 推送 2026-12-27 · [GitHub](https://github.com/arielshakaramiro/emerald-rag) · [官网](https://rag-service-fastapi-pgvector.vercel.app) · 个人维护

**印尼语客服 RAG 示例项目：带拒答门槛与数值溯源护栏**

针对虚构办公用品商店的印尼语客服 RAG 应用：FastAPI 与 pgvector 做检索，reranker 判定文档是否覆盖问题，通过阈值才调用语言模型回答，数字检查确保答案中的价格/时长来自原文；Web 控制台展示每条检索分数。提供 Vercel 部署路径（Gemini embedding、Groq 模型）与自托管路径（本地嵌入、微调 Llama 3.1 8B、需 GPU）；无环境变量时进入内存+关键词匹配的演示模式。作者声明阈值仅基于 9 个校准问题，限定条件较多。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- reranker 门槛：低于阈值的检索直接拒答，不调用 LLM
- 数值溯源护栏：答案中的每个数字必须出现在检索文本中
- Web 控制台展示每个 chunk 的分数与阈值关系
- 拒答不缓存、被点踩答案从缓存移除的缓存清理机制

## 适用场景

- 搭建带拒答与溯源能力的客服问答机器人
- 调试 RAG 检索分数与阈值校准
- 参考 FastAPI + pgvector + Next.js 的 RAG 架构实现

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L18: Customer service RAG for a fictional office supply store, in Indonesian. FastAPI and pgvector retrieve, a reranker 
> L44: |Language model|gpt-oss-20b on Groq, Gemini as backup|Llama 3.1 8B fine-tuned for Indonesian|

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/emerald-rag 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-28 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `550fbc017e90` · [字段定义](../../DATASET.md)*
