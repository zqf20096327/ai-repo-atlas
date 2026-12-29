# FaustoS88/Pydantic-AI-Pinescript-Expert

⭐ 72 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/FaustoS88/Pydantic-AI-Pinescript-Expert) · 个人维护

**为 TradingView 用户解答与生成 Pine Script v6 代码的 RAG agent**

基于 Pydantic AI 构建的问答与代码生成 agent：将 Pine Script v6 官方文档爬取后存入 PostgreSQL（pgvector），通过混合检索（向量+全文 rank fusion，MMR 去重）为回答提供文档依据。提供 Streamlit 网页、交互 shell、单次命令行三种接口，并暴露 Python API（retrieve 检索与 check 离线代码检查）。默认 OpenAI 模型，可经 OpenRouter 切换预设模型；可选 Logfire/Langfuse 追踪。需 Python 3.11+、PostgreSQL、OpenAI API key；RAGAS 评估显示 faithfulness 分数有限。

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

- 混合检索：向量+全文 rank fusion，再以 MMR 去除近重复
- 三种使用界面：Streamlit 网页、交互 shell、命令行单次查询
- Python API 暴露 retrieve（检索）与 check（离线 Pine 代码检查）
- 用 RAGAS 与新特性题集做检索/回答评估

## 适用场景

- 查询 Pine Script v6 函数用法并获取文档出处的回答
- 为 TradingView 生成自定义指标与策略脚本
- 在自己的 Python 程序中调用文档检索或离线代码检查

## 场景标签

`RAG` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: A Pydantic AI agent that answers questions about Pine Script v6, TradingView's language for indicators and strategi
> L24: - Three interfaces: a Streamlit web UI that keeps the chat history between sessions, an interactive shell, and sing
> L31: You need Python 3.11 or later, PostgreSQL with the pgvector extension, and an OpenAI API key for embeddings and the

## 星数曲线

```mermaid
xychart-beta
    title "FaustoS88/Pydantic-AI-Pinescript-Expert 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-29"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-11-30 71 → 2026-12-29 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `f5b92f39c7bd` · [字段定义](../../DATASET.md)*
