# liyedanpdx/reddit-ai-trends

⭐ 881 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动抓取 Reddit AI 社区并生成每日中英文趋势报告的工具**

通过 Reddit 官方 API 采集 AI 相关社区的中英文帖子，调用 LLM（经 Groq 或 OpenRouter）分析讨论内容并生成每日趋势报告，含今日要点、周度对比、月度技术演进等章节。支持图片视觉分析（Qwen-VL、Gemini）、YouTube 字幕提取、网页内容抓取（Firecrawl）与评论集成，所有增强数据均有数据库缓存以降低 API 成本。需配置 Reddit API 凭据与 LLM API key，依赖 Docker 与 MongoDB 存储。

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

- 扫描多个 AI 相关 subreddit，生成中英双语每日趋势报告
- 多模态内容分析：图片（Qwen-VL/Gemini）、YouTube 字幕、网页抓取
- 支持 Groq 与 OpenRouter 多家 LLM API
- Docker Compose 部署，MongoDB 持久化，数据库缓存降低 API 成本

## 适用场景

- 每日自动追踪 AI 社区的新兴技术讨论
- 对比历史数据发现 AI 领域的趋势变化
- 以中英文双语生成 AI 资讯报告供阅读

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 875 --> 882
    line [876, 878, 879, 880, 877, 879, 880, 881, 881]
```

2026-11-25 876 → 2026-12-24 881（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5c4ab2c73acb` · [字段定义](../../DATASET.md)*
