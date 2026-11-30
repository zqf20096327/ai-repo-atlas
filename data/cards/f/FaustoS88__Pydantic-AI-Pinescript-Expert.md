# FaustoS88/Pydantic-AI-Pinescript-Expert

⭐ 71 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/FaustoS88/Pydantic-AI-Pinescript-Expert) · 个人维护

**基于 Pydantic AI 的 Pine Script v6 RAG 问答与代码生成代理**

用 Pydantic AI 构建的 RAG 代理，面向 TradingView Pine Script v6：通过自研爬虫抓取官方文档，存入 PostgreSQL pgvector 向量库，检索采用混合搜索（BM25+向量）、MMR 去重与可选的 Anthropic Contextual Retrieval。提供 Streamlit Web UI、交互式 CLI 和单次查询三种入口，可按用户需求生成自定义指标与策略代码。RAG 流水线用 RAGAS 在 40 题测试集上评估，报告两轮改进的忠实度与上下文相关性指标。运行需 Python 3.11+、PostgreSQL（pgvector）与 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研爬虫处理 TradingView Pine Script v6 官方文档并存入 pgvector
- 混合检索：BM25+向量融合、MMR、代码感知分块、可选上下文重爬
- 三种交互入口：Streamlit UI、交互式 CLI、单次查询
- RAGAS 评估脚本与两档检索管线（Tier 1/Tier 2）可复现

## 适用场景

- 用自然语言查询 Pine Script v6 函数与语法
- 让代理生成 TradingView 自定义指标或策略代码
- 本地部署一套领域文档 RAG 系统并评估检索质量

## 场景标签

`RAG` `代码生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L8: A Retrieval-Augmented Generation (RAG) AI Agent built with Pydantic AI that serves as an expert on Pine Script v6, T
> L18: - **Multi-Provider Support**: Use either OpenAI or OpenRouter models as the LLM backend

## 星数曲线

```mermaid
xychart-beta
    title "FaustoS88/Pydantic-AI-Pinescript-Expert 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-20", "2026-11-26", "2026-11-30"]
    y-axis "stars" 66 --> 72
    line [67, 68, 67, 70, 71, 70, 71, 71]
```

2026-10-28 67 → 2026-11-30 71（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f410b8f15da4` · [字段定义](../../DATASET.md)*
