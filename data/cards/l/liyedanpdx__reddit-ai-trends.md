# liyedanpdx/reddit-ai-trends

⭐ 882 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 AI 社区并生成中英文趋势日报的工具**

通过 Reddit 官方 API 采集 AI 相关社区的帖子，调用 LLM（Groq 或 OpenRouter 多模型）分析帖子、总结讨论、追踪趋势，按日生成包含今日要点、周趋势对比、月度技术演进的报告，输出中英文双语并存入 MongoDB。支持视觉模型分析帖子图片、YouTube 字幕摘要与网页内容抓取摘要，所有增强数据带数据库缓存以降低 API 成本。部署依赖 Docker 与 Reddit/LLM API 凭证。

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

- 扫描多个 AI subreddit，生成每日中英文趋势报告
- 支持 Groq 与 OpenRouter 两种 LLM 通道及视觉模型（Qwen-VL、Gemini）分析图片
- YouTube 字幕、网页内容（Firecrawl）、社区评论等多源增强，可选配置
- 报告按年/月/日目录组织并自动更新 README 链接

## 适用场景

- 每天自动追踪 Reddit 上 AI 社区的热门话题
- 关注中英文 AI 讨论的差异与新技术的早期讨论
- 积累历史趋势数据做长期对比分析

## 场景标签

`工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L14: - **Real-time AI Trend Monitoring**: Track emerging AI technologies, discussions, and breakthroughs as they happen
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 876 --> 883
    line [878, 879, 880, 877, 879, 880, 881, 882]
```

2026-11-27 878 → 2026-12-26 882（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e6bb560ebed5` · [字段定义](../../DATASET.md)*
