# aleksey-karasev/Ultimate-Macroeconomics-Dashboard

⭐ 14 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/aleksey-karasev/Ultimate-Macroeconomics-Dashboard) · 个人维护

**宏观经济数据分析的 AI 交互式仪表盘**

多页 Streamlit 仪表盘，后端由 Docker 微服务组成：Postgres 存表格数据、Qdrant 存 30000+ 文章的新闻 RAG 语料，FastAPI 服务提供多智能体 AI 分析（LangGraph）、时间序列预测（ARIMA/Prophet/Chronos/XGBoost）、聚类与按需数据摄取，模型推理统一由 NVIDIA Triton 承载。覆盖 World Bank、Yahoo Finance、Binance、FRED 与 Eurostat 数据源。需 NVIDIA GPU 与容器工具包，首次启动需 1-2 小时下载数据。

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

- 多智能体 AI 分析师（LangGraph supervisor + workers）支持多模态输入（文本/图像/音频/文档）
- Triton 托管的预测与聚类模型，经 gRPC 调用
- 30000+ 文章新闻 RAG 语料与 150+ 预置图表
- Langfuse v4 追踪 AI 调用与嵌入

## 适用场景

- 浏览宏观经济指标图表并与 AI 分析师对话解读
- 对经济时间序列做预测与聚类分析
- 基于新闻 RAG 语料检索相关报道

## 场景标签

`数据分析` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23: `Ultimate Macroeconomics Dashboard` is an AI-powered macroeconomic analytics tool: a **multi-page Streamlit dashboa
> L43: * `agent` — `FastAPI` backend hosting the multi-agent AI analyst (LangGraph supervisor + specialised workers).
> L67: Prerequisites: Docker (with the Compose plugin) and a working **NVIDIA GPU + the NVIDIA Container Toolkit** — the `

## 星数曲线

```mermaid
xychart-beta
    title "aleksey-karasev/Ultimate-Macroeconomics-Dashboard 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-18", "2026-12-30"]
    y-axis "stars" 13 --> 16
    line [14, 15, 14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `64cd9aed2db9` · [字段定义](../../DATASET.md)*
