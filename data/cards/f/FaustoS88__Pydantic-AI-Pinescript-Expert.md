# FaustoS88/Pydantic-AI-Pinescript-Expert

⭐ 72 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/FaustoS88/Pydantic-AI-Pinescript-Expert) · 个人维护

**面向 TradingView 开发者的 Pine Script v6 问答与代码生成 RAG 助手**

基于 Pydantic AI 构建的 RAG agent，针对 TradingView 的 Pine Script v6 语言：将官方文档爬取后以 pgvector 存入 PostgreSQL，检索采用向量+全文混合搜索（秩融合合并、MMR 去重），agent 据此回答问题并生成指标/策略代码。提供 Streamlit 网页、交互 shell、单次命令行三种接口，并暴露 check（离线规则检查）与 retrieve（混合搜索）Python API。依赖 Python 3.11+、PostgreSQL/pgvector 与 OpenAI API key；另带 RAGAS 评测脚本与 OpenTelemetry 追踪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量+全文混合检索，秩融合合并后 MMR 去重
- 三种接口：Streamlit 网页、交互 shell、CLI 单次查询
- 暴露 check/retrieve 两个 Python API，供其他程序复用
- 内置 RAGAS 评测与 OTLP 追踪（Grafana/Logfire/Langfuse）

## 适用场景

- 查询 Pine Script v6 函数用法并获取文档出处的解答
- 为 TradingView 生成自定义指标和策略脚本
- 复用其检索与离线检查 API 构建自己的工具

## 场景标签

`RAG` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: A Pydantic AI agent that answers questions about Pine Script v6, TradingView's language for indicators and strategi
> L23: - Answers and Pine Script code grounded in the v6 documentation. Hybrid search combines vector and full-text result

## 星数曲线

```mermaid
xychart-beta
    title "FaustoS88/Pydantic-AI-Pinescript-Expert 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-12", "2026-12-22"]
    y-axis "stars" 69 --> 73
    line [70, 71, 72, 72]
```

2026-11-23 70 → 2026-12-22 72（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9cca1c01f04d` · [字段定义](../../DATASET.md)*
