# liyedanpdx/reddit-ai-trends

⭐ 877 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**扫描 Reddit 中英文 AI 社区，自动生成每日趋势报告**

通过 Reddit 官方 API 抓取 AI 相关子版块帖子，调用 Groq 或 OpenRouter 提供的 LLM（含 DeepSeek、Gemini、Qwen）分析帖子、总结讨论并追踪趋势，按日生成英文与中文报告，存储于按年/月/日组织的目录并自动更新 README 链接。支持图片视觉分析、YouTube 字幕提取、Firecrawl 网页内容抓取等可选富化步骤，所有富化数据均有数据库缓存以降低 API 成本。需 Reddit API 凭据与 LLM API key，提供 Docker Compose 部署与手动定时运行两种方式。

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

- 抓取多 subreddit 数据并生成每日/周度/月度趋势对比报告
- 支持 Groq 与 OpenRouter 两种 API 通道，报告支持英文与中文
- 可选富化：视觉模型分析图片、YouTube 字幕总结、Firecrawl 网页抓取、评论集成与机器人过滤
- 数据库缓存富化结果，Docker Compose 一键部署，MongoDB 持久化历史数据

## 适用场景

- 每天自动追踪 Reddit AI 社区的热门话题与新兴技术
- 以中英文双语生成 AI 领域趋势报告供团队阅读
- 对比历史数据发现新兴趋势模式

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L14: - **Real-time AI Trend Monitoring**: Track emerging AI technologies, discussions, and breakthroughs as they happen
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-11"]
    y-axis "stars" 873 --> 881
    line [874, 875, 876, 878, 879, 880, 877, 877]
```

2026-11-12 874 → 2026-12-11 877（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `586bb2bf4601` · [字段定义](../../DATASET.md)*
