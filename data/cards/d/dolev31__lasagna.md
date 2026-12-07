# dolev31/lasagna

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/dolev31/lasagna) · [官网](https://dolev31.github.io/lasagna/) · 组织维护

**RAG 组件组合效应的测量框架：替换单级并检验增益**

围绕论文《Retrieval Augmented Generation Compositionality》构建的 RAG 评测框架：将流水线分为 ingest→chunk→embed→retrieve→rerank→augment→agentic loop→generate 八级，每次只换一级（一个 config key），其余固定，用配对 sign-flip 检验、Holm-Bonferroni 校正和 2×2 交互检验判定组件增益是否在组合中成立。以 LangChain/LangGraph 为核心依赖，PyPI 包为 lasagna-rag，另提供 REST API、MCP server、Docker 与 CLI。首个版本，无预构建索引，安装含 torch 约 1.3–3.2 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 八个 RAG 阶段均可通过单个 config key 交换，被测组件替换而非叠加内置件
- 配对 sign-flip 检验、Holm 校正 p 值、2×2 交互检验与完整性校验结果包
- 内置组件在 SciFact/NFCorpus 上复现已发表 NDCG@10（偏差≤0.008）
- speed profile 无 LLM、无 API key，含 92 MB 嵌入模型

## 适用场景

- 验证新 reranker 的增益在完整流水线中是否仍然成立
- 论文或评审中为组件贡献给出显著性检验结果
- 通过 MCP/REST 给 agent 接入自己文档的检索

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Code for **Retrieval Augmented Generation Compositionality**
> L66: Lasagna is not an alternative to LangChain, LlamaIndex or RAGAS: LangChain and
> L76: What it adds is the measurement apparatus: a paired sign-flip test with t

## 星数曲线

```mermaid
xychart-beta
    title "dolev31/lasagna 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-19", "2026-11-25", "2026-12-07"]
    y-axis "stars" 15 --> 40
    line [17, 34, 35, 36, 37, 38, 38]
```

2026-11-07 17 → 2026-12-07 38（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5331207441bc` · [字段定义](../../DATASET.md)*
