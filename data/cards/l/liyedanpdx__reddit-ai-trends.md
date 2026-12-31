# liyedanpdx/reddit-ai-trends

⭐ 883 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**为关注 AI 动态的用户自动生成 Reddit AI 趋势日报**

该工具通过 Reddit 官方 API 抓取英文与中文 AI 相关社区帖子，调用 LLM（Groq 或 OpenRouter 提供的模型）分析并生成每日趋势报告，包含当日要点、周度对比、月度技术演进等内容。支持图像分析（Qwen-VL、Gemini）、YouTube 视频转录摘要、网页抓取摘要（Firecrawl）、评论整合与机器人过滤；所有富化数据有数据库缓存以降低 API 成本。运行依赖 Docker 与 MongoDB，可定时生成报告并自动更新 README 链接。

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

- 英文与中文双语报告生成
- 多模态内容分析：图像（Qwen-VL/Gemini）、YouTube 转录、网页抓取（Firecrawl）
- 支持 Groq 与 OpenRouter 多个 LLM 提供方
- 数据库缓存富化数据以减少 API 调用，Docker Compose 部署

## 适用场景

- 每天自动追踪 AI 社区的热门讨论与新兴趋势
- 以双语形式生成并归档 AI 领域日报
- 监控多个 AI subreddit 中小社区的独特讨论

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs
> L64: - Docker and Docker Compose

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 876 --> 884
    line [879, 880, 877, 879, 880, 881, 882, 883, 883]
```

2026-12-02 879 → 2026-12-31 883（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1c849d69d94` · [字段定义](../../DATASET.md)*
