# jrniemiec/embercast

⭐ 5 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/jrniemiec/embercast) · 个人维护

**从社交与开放数据流实时检测热点并生成网络头版的应用**

Embercast 持续读取 Bluesky firehose 与 Wikipedia 编辑流，将帖子嵌入向量后聚类，用突发检测找出讨论量骤升的话题，由本地 LLM 生成标题、摘要与分类，最终排版为可交互的新闻头版网页，支持历史日期回看与话题放大。管道以 Go 编写、Kafka 连接各进程，单台 Mac mini 每日嵌入超 130 万帖子；数据以 Parquet 归档，可用 DuckDB 查询，指标经 Prometheus/Grafana 暴露。仅检测，不预测、不训练模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日嵌入 130 万+帖子，本地 Ollama 模型（nomic-embed-text、qwen3:8b），OpenAI 作为后备
- 聚类+突发检测在数分钟内呈现新兴话题
- Kafka 进程间管道，含游标恢复、陈旧数据检测与追平后再发布机制
- 全链路可观测：Prometheus 指标、Grafana 面板、Parquet 归档可用 DuckDB 查询

## 适用场景

- 实时看到互联网上正在升温的话题头版
- 回看过去每天的头版了解当时的讨论热点
- 对选定领域（如科技新闻）提高话题敏感度

## 场景标签

`语义搜索` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Embercast follows public streams of what people are posting and editing,
> L84:  **rising**, and a local LLM (`qwen3:8b`) gives it a title, summary, kind
> L90: 6. **Publish.** The web server lays out the open events as a newspaper

## 星数曲线

```mermaid
xychart-beta
    title "jrniemiec/embercast 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-25 5 → 2026-12-26 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b0d27ded72e4` · [字段定义](../../DATASET.md)*
