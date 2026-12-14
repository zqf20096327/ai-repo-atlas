# liyedanpdx/reddit-ai-trends

⭐ 877 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**扫描中英文 AI 社区、自动生成每日趋势报告的工具**

通过 Reddit 官方 API 抓取多个 AI 相关子版块帖子，调用 Groq 或 OpenRouter 的 LLM（含 DeepSeek、Gemini、Qwen 等）做帖子分析、图片描述、YouTube 字幕与网页内容摘要，生成每日/周度/月度趋势报告，按年月日目录组织并自动更新 README 链接。支持中英双语报告、数据库缓存以减少 API 调用、Docker Compose 部署、MongoDB 持久化，监控子版块与模型参数可在 config.py 中配置。运行需要 Reddit API 凭证与 LLM API key。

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

- 抓取多个 AI 子版块帖子并按日生成趋势报告
- 支持图片视觉分析、YouTube 字幕摘要与 Firecrawl 网页摘要
- 支持 Groq 与 OpenRouter 两种 API，缓存降低调用成本
- 报告支持英文与中文双语输出

## 适用场景

- 每天跟踪 AI 社区热议话题与新兴技术
- 对比当前讨论与历史数据发现趋势变化
- 关注中英文两个圈层的 AI 讨论差异

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs
> L21: - **Detailed Trend Analysis**: Generate in-depth reports including today's highlights, weekly trend comparisons, mo

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-14"]
    y-axis "stars" 875 --> 881
    line [876, 878, 879, 880, 877, 877]
```

2026-11-15 876 → 2026-12-14 877（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `1b70c0f46900` · [字段定义](../../DATASET.md)*
