# liyedanpdx/reddit-ai-trends

⭐ 878 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit 中英文 AI 社区并生成每日趋势报告**

基于 Reddit 官方 API 采集中英文 AI 相关子版块帖子的趋势监控工具，调用 LLM（Groq/OpenRouter，含 DeepSeek、Gemini、Qwen 等模型）分析帖子、总结讨论并按日生成报告。支持视觉模型分析帖子图片、YouTube 视频转写摘要、Firecrawl 网页内容抓取、评论集成与机器人过滤；提供数据库缓存以减少 API 调用、MongoDB 持久化、按年/月/日组织报告目录、README 自动更新链接。部署依赖 Docker 与 Reddit API 凭据。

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

- 中英文双语社区采集与双语报告生成
- 视觉模型图片分析、YouTube 转写摘要、网页抓取多模态内容处理
- 数据库缓存所有富化数据以降低 API 成本
- 支持 Groq 与 OpenRouter 两种 API 通道

## 适用场景

- 每天定时生成 AI 领域社区热点排名与趋势对比
- 追踪新兴 AI 技术在 Reddit 上的讨论动态
- 对比当前与历史数据发现早期趋势信号

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L21: - **Detailed Trend Analysis**: Generate in-depth reports including today's highlights, weekly trend comparisons, mo
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-26", "2026-12-01"]
    y-axis "stars" 870 --> 879
    line [871, 872, 871, 873, 874, 875, 876, 878, 878]
```

2026-10-29 871 → 2026-12-01 878（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a3ccced74e72` · [字段定义](../../DATASET.md)*
