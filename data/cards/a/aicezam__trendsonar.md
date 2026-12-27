# aicezam/trendsonar

⭐ 51 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/aicezam/trendsonar) · [官网](https://ainews.izam.cn) · 个人维护 · 中文 README

**新闻舆情与热点趋势洞察系统，自动聚类、分析并生成报告**

从配置的新闻源（RSS/XML/JSON/网页热点源）持续抓取内容，结合 Embedding、OpenAI-compatible 大模型与 Crawl4AI/Playwright 正文补抓，对新闻做聚类去重、摘要、分类、情感分析、关键词实体提取、专题整理与报告生成；内置基于 PydanticAI 的新闻智能体，支持工具调用与语义搜索。提供 Docker Compose、Docker CLI 与源码三种部署方式，含管理后台与定时任务流程。README 提示效果依赖新闻源质量与数据积累，建议作辅助分析工具使用。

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

- Embedding 相似度与 AI 核验的多来源事件去重聚合
- 专题追踪：候选事件簇发现、时间轴与趋势仪表盘
- 按功能配置的 AI 路由（主力/备用模型，摘要/情感/聚类等分路）
- PydanticAI 新闻智能体，支持自定义 HTTP 工具与 SSRF 防护

## 适用场景

- 搭建个人或团队内部的资讯观察台
- 跟踪行业动态和公共事件进展并沉淀关键词报告
- 生成每日热点简报和日报/周报/月报
- 通过智能体用自然语言检索本地新闻库

## 场景标签

`语义搜索` `网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: TrendSonar 是一个面向新闻热点聚合、事件去重、专题追踪、舆情报告和新闻智能体问答的 Web 工具。它会从配置的新闻源中持续抓取内容，结合 Embedding、OpenAI-compatible 大模型、Crawl4AI/P
> L61: - 基于 PydanticAI 构建新闻智能体，支持连续对话和工具调用事件流。

## 星数曲线

```mermaid
xychart-beta
    title "aicezam/trendsonar 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 47 --> 52
    line [48, 49, 50, 51, 51]
```

2026-11-28 48 → 2026-12-27 51（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `820d567726df` · [字段定义](../../DATASET.md)*
