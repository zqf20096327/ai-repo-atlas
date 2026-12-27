# liyedanpdx/reddit-ai-trends

⭐ 883 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**每日自动扫描 Reddit AI 社区生成中英文趋势报告的工具**

通过 Reddit 官方 API 抓取多个 AI 相关 subreddit 的帖子，调用 LLM（经 Groq 或 OpenRouter）分析、总结讨论并追踪趋势，按日生成分级报告，存入年/月/日目录并自动更新 README 链接。支持图片视觉模型分析（Qwen-VL、Gemini）、YouTube 视频转录摘要、Firecrawl 网页摘要与社区评论整合，所有增强数据入库缓存以降低 API 成本。Docker Compose 部署，MongoDB 持久化，需自备 Reddit API 凭据与 LLM API key。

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

- 扫描 AI 相关 subreddit 并生成每日中英文趋势报告
- 多模态内容分析：图片视觉模型、YouTube 转录、Firecrawl 网页摘要
- 支持 Groq 与 OpenRouter 多个 LLM 提供商
- 数据库缓存增强数据以减少 API 调用，Docker + MongoDB 部署

## 适用场景

- 每天自动跟踪 AI 社区的热门话题与新兴技术
- 对比当前趋势与历史数据发现新出现的模式
- 获取小众 AI 社区中可能被忽视的讨论

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 876 --> 884
    line [878, 879, 880, 877, 879, 880, 881, 882, 883]
```

2026-11-28 878 → 2026-12-27 883（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8ade70c8ffa0` · [字段定义](../../DATASET.md)*
