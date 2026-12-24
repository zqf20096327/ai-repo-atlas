# liyedanpdx/reddit-ai-trends

⭐ 881 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit AI 社区并生成中英双语趋势报告的工具**

通过 Reddit 官方 API 采集多个 AI 相关 subreddit 的帖子，调用 LLM（Groq 或 OpenRouter 通道）分析帖子、总结讨论并按日生成热度排名与趋势报告，支持英文与中文双语输出。除文本外还提供可选增强：视觉模型（Qwen-VL、Gemini）分析帖子图片、YouTube 视频字幕提取与摘要、Firecrawl 抓取网页内容、社区评论集成并过滤机器人。所有增强数据写入数据库缓存以减少 API 调用，报告按年/月/日目录存放并自动更新 README 链接，数据经 MongoDB 持久化。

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

- 多 subreddit 数据采集并生成每日热度排名与趋势报告
- 双语（英文/中文）报告生成
- 可选视觉模型分析图片、YouTube 字幕摘要、Firecrawl 网页抓取
- 数据库缓存与 MongoDB 持久化，支持 Docker 部署与定时生成

## 适用场景

- 每日自动跟踪 AI 社区的热门讨论与新兴技术
- 生成中英文双语 AI 趋势日报
- 对比历史数据识别上升趋势与小众社区的独特讨论

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L21: - **Detailed Trend Analysis**: Generate in-depth reports including today's highlights, weekly trend comparisons, mo

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 875 --> 882
    line [876, 878, 879, 880, 877, 879, 880, 881, 881]
```

2026-11-25 876 → 2026-12-24 881（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6098c49d7b26` · [字段定义](../../DATASET.md)*
