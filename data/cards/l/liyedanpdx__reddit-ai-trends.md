# liyedanpdx/reddit-ai-trends

⭐ 877 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit AI 社区并生成中英文趋势日报**

通过 Reddit Official API 采集 AI 相关 subreddit 的帖子，调用 LLM（Groq/OpenRouter）分析并生成每日趋势报告，含当日要点、周度对比与月度技术演进；支持视觉模型分析帖子图片、YouTube 字幕摘取、Firecrawl 网页摘要与评论集成（带机器人过滤）。所有增强数据入库缓存以降低 API 成本，报告按年/月/日目录存储并自动更新 README 链接。部署依赖 Docker 与 MongoDB，需自备 Reddit 与 LLM API 密钥。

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

- 扫描英文与中文 AI 社区，生成双语趋势报告
- 视觉模型分析帖子图片、YouTube 转录与网页摘要等可选增强
- 支持 Groq 与 OpenRouter 多 LLM 提供方，数据库缓存降低 API 成本
- Docker Compose 部署，支持定时（如每 24 小时）生成

## 适用场景

- 每天自动追踪 AI 社区的新兴话题排行
- 对比当前讨论与历史数据发现趋势模式
- 关注小型 AI 社区中易被忽略的讨论

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs
> L27: - **Docker Deployment**: Easy containerized deployment

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12"]
    y-axis "stars" 874 --> 881
    line [875, 876, 878, 879, 880, 877, 877]
```

2026-11-13 875 → 2026-12-12 877（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `fa4ed773a5be` · [字段定义](../../DATASET.md)*
