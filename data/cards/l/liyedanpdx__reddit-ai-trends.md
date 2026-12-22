# liyedanpdx/reddit-ai-trends

⭐ 881 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动抓取 Reddit AI 社区并用 LLM 生成每日趋势报告**

基于 Reddit 官方 API 抓取中英文 AI 相关子版块帖子，调用 Groq 或 OpenRouter 提供的 LLM 对帖子做摘要、话题分析与趋势排名，按年/月/日目录生成双语趋势报告并自动更新 README 链接。支持可选的图像分析（Qwen-VL、Gemini）、YouTube 字幕提取、网页抓取（Firecrawl）与评论集成，所有增强数据缓存入 MongoDB 以减少 API 调用。需自备 Reddit API 凭据与 LLM API key，支持 Docker Compose 定时运行。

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

- 中英文双语 Reddit AI 社区数据采集与趋势报告生成
- 支持 Groq 与 OpenRouter 多种 LLM 提供方
- 可选图像、YouTube、网页内容增强分析，数据库缓存降低成本
- Docker Compose 部署，支持定时（--interval 24）生成

## 适用场景

- 每天自动生成 AI 领域热点话题排名报告
- 追踪小型 AI 社区中可能被忽视的讨论
- 按周/月对比 AI 话题的演进趋势

## 场景标签

`网页抓取` `数据分析` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs
> L21: - **Detailed Trend Analysis**: Generate in-depth reports including today's highlights, weekly trend comparisons, mo

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 875 --> 882
    line [876, 878, 879, 880, 877, 879, 880, 881, 881]
```

2026-11-23 876 → 2026-12-22 881（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b4148d2b3efe` · [字段定义](../../DATASET.md)*
