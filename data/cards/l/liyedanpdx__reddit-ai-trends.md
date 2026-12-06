# liyedanpdx/reddit-ai-trends

⭐ 880 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit AI 社区并用 LLM 生成中英文趋势日报的工具**

通过 Reddit 官方 API 抓取多个 AI 相关子版块帖子，调用 Groq 或 OpenRouter 提供的 LLM（含 DeepSeek、Gemini、Qwen 等）分析帖子并生成每日趋势报告，覆盖当日要点、周度对比、月度技术演进；还支持视觉模型分析帖内图片、YouTube 视频转录摘要、Firecrawl 网页摘要与评论集成（含机器人过滤）。所有富化数据落库缓存以减少 API 调用，报告按年/月/日目录存放并自动更新 README 链接。运行依赖 Docker Compose、MongoDB、Reddit API 凭据与 LLM API key。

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

- 中英文双语报告，按年/月/日目录组织并自动更新 README 链接
- 多模态富化：Qwen-VL/Gemini 图片分析、YouTube 转录摘要、Firecrawl 网页摘要
- 支持 Groq 与 OpenRouter 两个 LLM 通道，模型可经 .env 配置
- 数据库缓存所有富化结果以减少 API 调用，MongoDB 持久化历史数据

## 适用场景

- 每天自动生成 AI 社区热点话题排名报告
- 跟踪中英文 AI 社区的新兴技术与讨论趋势
- 对比当前与历史趋势发现新出现的模式

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs
> L14: - **Real-time AI Trend Monitoring**: Track emerging AI technologies, discussions, and breakthroughs as they happen

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 870 --> 881
    line [871, 873, 874, 875, 876, 878, 879, 880, 880]
```

2026-11-06 871 → 2026-12-06 880（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `903361276c87` · [字段定义](../../DATASET.md)*
