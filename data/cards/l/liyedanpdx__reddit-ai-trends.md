# liyedanpdx/reddit-ai-trends

⭐ 880 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动抓取 Reddit AI 社区帖子生成中英文每日趋势报告**

基于 Reddit 官方 API 定时采集 AI 相关子版块的帖子，用 LLM（经 Groq 或 OpenRouter 接入 DeepSeek、Gemini、Qwen 等模型）分析讨论内容并生成每日趋势报告，支持中英双语输出、图片视觉分析、YouTube 视频转录摘要与网页内容抓取。数据经 MongoDB 持久化并做数据库缓存以减少 API 调用。通过 Docker Compose 部署或手动以 Python 脚本运行，支持定时生成。需要自备 Reddit API 凭据与 LLM API key。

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

- 中英双语每日趋势报告，按年/月/日目录归档
- 图片视觉分析（Qwen-VL、Gemini）、YouTube 转录与网页抓取摘要（Firecrawl）
- 数据库缓存机制减少 API 成本
- Docker Compose 部署与定时任务生成

## 适用场景

- 每天自动跟踪 AI 社区的热门话题与新兴技术动向
- 对比当期与历史趋势，发现跨社区讨论模式
- 生成中英文双语 AI 行业观察报告

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 870 --> 881
    line [871, 873, 874, 875, 876, 878, 879, 880, 880]
```

2026-11-07 871 → 2026-12-07 880（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `17f36bbacca4` · [字段定义](../../DATASET.md)*
