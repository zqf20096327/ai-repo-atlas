# liyedanpdx/reddit-ai-trends

⭐ 880 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**用 LLM 自动生成 Reddit AI 社区中英文趋势日报的工具**

通过 Reddit 官方 API 抓取 AI 相关 subreddits 的帖子，支持英文与中文社区；用 LLM（Groq 或 OpenRouter，含 DeepSeek/Gemini/Qwen 等）分析帖子并生成日报，内容含当日要点、周趋势对比、月度技术演进等。可选富化功能包括 Qwen-VL/Gemini 视觉模型分析图片、YouTube 视频字幕提取与摘要、Firecrawl 网页抓取摘要、社区评论集成（含机器人过滤）。所有富化数据有数据库缓存以降低 API 成本，报告按年/月/日目录存储，支持 Docker Compose 部署与定时生成，依赖 MongoDB 持久化数据。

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

- 扫描英中双语 AI 社区，自动生成每日趋势报告
- 支持 Groq 与 OpenRouter 多 LLM 提供方，可选 Qwen-VL/Gemini 视觉分析
- YouTube 字幕提取、Firecrawl 网页摘要、评论集成等可选富化
- 数据库缓存富化结果以降低 API 成本，报告按年月日归档

## 适用场景

- 每天自动生成 AI 领域 Reddit 热点趋势日报
- 跟踪新兴 AI 技术在小众社区中的讨论
- 对比历史数据发现正在升温的技术话题

## 场景标签

`AI 写作` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 870 --> 881
    line [872, 871, 873, 874, 875, 876, 878, 879, 880, 880]
```

2026-11-01 872 → 2026-12-04 880（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `f21cd400e3ac` · [字段定义](../../DATASET.md)*
