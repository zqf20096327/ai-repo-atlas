# liyedanpdx/reddit-ai-trends

⭐ 883 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护

**自动抓取 Reddit AI 社区并用 LLM 生成每日趋势报告的工具**

通过 Reddit 官方 API 抓取 AI 相关社区的中英文帖子，使用 Groq 或 OpenRouter 的 LLM（如 DeepSeek、Gemini、Qwen）分析帖子、总结关键讨论，按日/月目录生成中英双语趋势报告，含今日要点、周趋势对比、月度技术演化。支持视觉模型分析帖子图片（Qwen-VL、Gemini）、YouTube 字幕提取、Firecrawl 网页摘要与社区评论集成（带机器人过滤）。所有增强内容有数据库缓存以降低 API 成本；增强功能均可通过 .env 配置为可选；提供 Docker Compose 部署与手动 pip 运行两种方式，数据存入 MongoDB。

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

- 中英双语 AI 社区趋势报告，按年/月/日目录组织并自动更新 README 链接
- 多 LLM 供应商支持（Groq、OpenRouter，含 DeepSeek/Gemini/Qwen 等模型）
- 多模态内容分析：视觉模型识图、YouTube 字幕提取、Firecrawl 网页摘要、评论集成
- Docker 部署 + MongoDB 持久化 + 数据库缓存降低 API 成本

## 适用场景

- 每天自动跟踪 AI 领域在 Reddit 上的新兴技术讨论
- 生成中英双语报告了解不同 AI 社区的热门话题
- 对比历史数据发现正在兴起的趋势方向

## 场景标签

`网页抓取` `数据分析` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs
> L21: - **Detailed Trend Analysis**: Generate in-depth reports including today's highlights, weekly trend comparisons, mo

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 876 --> 884
    line [880, 877, 879, 880, 881, 882, 883, 883]
```

2026-12-04 880 → 2027-01-02 883（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8023f70ccb47` · [字段定义](../../DATASET.md)*
