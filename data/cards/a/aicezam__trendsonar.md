# aicezam/trendsonar

⭐ 52 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/aicezam/trendsonar) · [官网](https://ainews.izam.cn) · 个人维护 · 中文 README

**面向个人/团队的新闻热点聚合与舆情报告 Web 工具**

从配置的新闻源持续抓取内容，对新闻进行聚类去重、摘要、分类、情感分析、关键词实体提取，并生成专题时间轴与日报/周报/月报。AI 分析通过 OpenAI-compatible API 接入，支持主力/备用模型按功能路由；内置基于 PydanticAI 的新闻智能体，支持连续对话、工具调用与自定义 HTTP 工具。Docker Compose 或本地 Python 3.11 运行，正文补抓依赖 Playwright/Chromium。README 建议作为辅助阅读与分析工具使用，重要结论回看原文核验。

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

- 热点自动聚类去重、情感与实体分析、专题时间轴与报告图表生成
- 基于 PydanticAI 的新闻智能体，支持工具调用事件流与自定义 HTTP 工具
- OpenAI-compatible API 接入，主力/备用模型按功能路由（AI_ROUTE）
- RSS/XML、JSON 接口与网页热点源采集，管理后台维护新闻源健康状态

## 适用场景

- 搭建个人或团队内部的行业资讯观察台
- 跟踪公共事件进展并沉淀关键词报告
- 生成每日热点简报和舆情分析报告
- 通过智能体按自然语言检索本地新闻库

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: TrendSonar 是一个面向新闻热点聚合、事件去重、专题追踪、舆情报告和新闻智能体问答的 Web 工具。它会从配置的新闻源中持续抓取内容，结合 Embedding、OpenAI-compatible 大模型、`curl_cffi
> L41: - 支持主力模型、备用模型和按功能配置的 AI 路由，例如摘要、情感、聚类、专题、报告、对话。
> L61: - 基于 PydanticAI 构建新闻智能体，支持连续对话和工具调用事件流。

## 星数曲线

```mermaid
xychart-beta
    title "aicezam/trendsonar 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-12-04 48 → 2027-01-02 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `00bcd3003376` · [字段定义](../../DATASET.md)*
