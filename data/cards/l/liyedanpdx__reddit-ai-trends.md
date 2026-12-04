# liyedanpdx/reddit-ai-trends

⭐ 880 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**扫描中英文 Reddit AI 社区，自动生成每日趋势报告**

通过 Reddit 官方 API 抓取多个 AI 相关子版块帖子，调用 LLM（Groq/OpenRouter）分析帖子、提取图片描述（Qwen-VL/Gemini 视觉模型）、YouTube 字幕与网页内容（Firecrawl），生成含当日热点、周环比、月度技术演进的英文/中文双语文本报告，按年/月/日目录存储并自动更新 README 链接。依赖 Docker Compose 与 MongoDB 持久化，支持数据库缓存降低 API 成本，各富化功能可经 .env 配置启用。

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

- 每日生成英文/中文双语文 AI 趋势报告
- 多模态富化：视觉模型图片分析、YouTube 字幕提取、Firecrawl 网页摘要
- 支持 Groq 与 OpenRouter 多家 LLM 提供商
- Docker Compose 部署 + MongoDB 持久化与缓存

## 适用场景

- 每天自动追踪 Reddit AI 社区的热点话题排行
- 对比历史数据发现新兴技术趋势
- 以中文/英文报告形式了解 AI 社区讨论动态

## 场景标签

`数据分析` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3b3ee6d67feb` · [字段定义](../../DATASET.md)*
