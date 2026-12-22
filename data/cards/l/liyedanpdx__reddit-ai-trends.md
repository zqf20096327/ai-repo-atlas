# liyedanpdx/reddit-ai-trends

⭐ 881 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit AI 社区并生成每日中英文趋势报告的工具**

通过 Reddit 官方 API 抓取 AI 相关 subreddit 帖子，调用 LLM（Groq/OpenRouter）进行总结与趋势分析，按天生成包含今日要点、周趋势对比、月度技术演进的报告，支持英文与中文双语输出。可选启用视觉模型（Qwen-VL、Gemini）分析帖子图片、提取 YouTube 视频转录、经 Firecrawl 抓取网页内容并整合社区评论。所有增强结果存入 MongoDB 缓存以减少 API 调用；通过 Docker Compose 或 pip 依赖安装运行，报告按年/月/日目录组织。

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

- 多 subreddit 数据采集并按天生成趋势排名报告
- 双语（英文/中文）报告输出
- 可选图片/视频转录/网页内容增强，含数据库缓存降低 API 成本
- 支持 Groq 与 OpenRouter 两种 LLM API，Docker Compose 部署

## 适用场景

- 每天自动追踪 Reddit 上 AI 领域的热门话题
- 生成中英双语 AI 社区趋势报告并自动更新链接
- 对比历史数据发现新兴技术趋势

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs
> L27: - **Docker Deployment**: Easy containerized deployment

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7afff0194541` · [字段定义](../../DATASET.md)*
