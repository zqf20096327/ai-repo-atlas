# FaustoS88/Pydantic-AI-Pinescript-Expert

⭐ 71 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/FaustoS88/Pydantic-AI-Pinescript-Expert) · 个人维护

**基于 Pydantic AI 的 Pine Script v6 问答与代码生成 RAG agent**

面向 TradingView 脚本开发者的 RAG agent：将 Pine Script v6 官方文档爬取并索引到 PostgreSQL/pgvector，通过混合检索（向量+全文排序融合、MMR 去重）为 Pydantic AI agent 提供检索工具，回答问题并生成指标/策略代码。提供 Streamlit 网页、交互 shell、命令行单查询三种界面。需 Python 3.11+、PostgreSQL/pgvector 与 OpenAI API key（embedding 与默认 LLM 必需），可选 OpenRouter 换模型，可选 Crawl4AI 浏览器渲染爬取。附 RAGAS 与新特性评估脚本。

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

- 混合检索：向量+全文 rank fusion 合并，MMR 去近重复
- 三种界面：Streamlit Web UI、交互 shell、CLI 单查询
- 支持 OpenAI 默认模型或任意 OpenRouter 模型预设
- 内置 RAGAS 评估与 Pine Script 新特性问答评估脚本

## 适用场景

- 查询 Pine Script v6 函数用法并获得带文档依据的回答
- 让 agent 生成自定义 TradingView 指标或策略代码
- 本地复现和对比不同检索配置的 RAGAS 评估结果

## 场景标签

`代码生成` `RAG` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L8: A Pydantic AI agent that answers questions about Pine Script v6, TradingView's language for indicators and strategie
> L15: - Answers and Pine Script code grounded in the v6 documentation, found by hybrid search: vector and full-text resul
> L17: - OpenAI by default, or any OpenRouter model, with presets for common choices

## 星数曲线

```mermaid
xychart-beta
    title "FaustoS88/Pydantic-AI-Pinescript-Expert 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-16", "2026-11-20", "2026-11-26", "2026-12-06"]
    y-axis "stars" 66 --> 72
    line [67, 70, 71, 70, 71, 71]
```

2026-11-06 67 → 2026-12-06 71（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d6229932eab5` · [字段定义](../../DATASET.md)*
