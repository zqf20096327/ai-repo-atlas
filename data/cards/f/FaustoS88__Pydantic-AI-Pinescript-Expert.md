# FaustoS88/Pydantic-AI-Pinescript-Expert

⭐ 72 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/FaustoS88/Pydantic-AI-Pinescript-Expert) · 个人维护

**基于 Pydantic AI 的 Pine Script v6 问答与代码生成 RAG Agent**

面向 TradingView Pine Script v6 的检索增强问答代理：抓取官方文档入库 PostgreSQL+pgvector，通过混合检索（向量+全文，rank fusion 合并、MMR 去重）为回答提供依据，可回答概念问题、给出代码示例并生成自定义指标/策略。提供 Streamlit 网页、交互 shell、单条命令三种界面，附带 RAGAS 与新特性评测脚本、OpenTelemetry+Grafana 追踪面板。需 Python 3.11+、PostgreSQL(pgvector) 与 OpenAI API key，可选 Docker 运行数据库。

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

- 混合检索：向量+全文 rank fusion 合并，MMR 去重，代码块不拆分
- 三种界面：Streamlit Web UI、交互 shell、单条命令查询
- 可选 Contextual Retrieval：抓取时由 LLM 为每个 chunk 写上下文前缀
- OpenTelemetry 追踪 + Grafana 面板展示每步耗时、token 与成本

## 适用场景

- 查询 Pine Script v6 函数用法与概念（如 RSI、request.security）
- 生成自定义 TradingView 指标或策略脚本
- 参照评测脚本复现 RAG 检索质量与回答忠实度对比

## 场景标签

`代码生成` `模型评测` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L16: A Pydantic AI agent that answers questions about Pine Script v6, TradingView's language for indicators and strategi
> L23: - Answers and Pine Script code grounded in the v6 documentation, found by hybrid search: vector and full-text resul

## 星数曲线

```mermaid
xychart-beta
    title "FaustoS88/Pydantic-AI-Pinescript-Expert 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-12", "2026-12-18"]
    y-axis "stars" 69 --> 73
    line [71, 70, 71, 72, 72]
```

2026-11-19 71 → 2026-12-18 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `201a88b62f64` · [字段定义](../../DATASET.md)*
