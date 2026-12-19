# liyedanpdx/reddit-ai-trends

⭐ 880 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit 中英文 AI 社区并生成每日趋势报告**

通过 Reddit 官方 API 采集 AI 相关子版块的帖子，用 LLM（经 Groq 或 OpenRouter）分析并生成包含当日要点、周度对比、月度技术演进的日报，支持中英文双语输出。内容增强功能包括视觉模型分析帖内图片、YouTube 视频字幕提取摘要、Firecrawl 网页抓取摘要，均通过 .env 可选配置并带数据库缓存以降低 API 成本。部署依赖 Docker Compose 与 MongoDB 持久化，支持定时生成报告，报告按年/月/日目录组织。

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

- 扫描多个 AI 子版块，生成当日要点/周度对比/月度演进的趋势报告
- 视觉模型分析图片、YouTube 字幕摘要、Firecrawl 网页抓取等可选增强，全部带数据库缓存
- 支持 Groq 与 OpenRouter 两种 API，OpenRouter 可访问数十种模型
- Docker Compose 一键部署，MongoDB 持久化，支持定时任务

## 适用场景

- 每日自动追踪中英文 AI 社区的热点话题
- 对比历史数据发现新兴 AI 技术趋势
- 将小众社区中被忽视的重要讨论纳入监控

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs
> L21: - **Detailed Trend Analysis**: Generate in-depth reports including today's highlights, weekly trend comparisons, mo

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-19"]
    y-axis "stars" 875 --> 881
    line [876, 878, 879, 880, 877, 879, 879]
```

2026-11-20 876 → 2026-12-19 879（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `03fb997549cc` · [字段定义](../../DATASET.md)*
