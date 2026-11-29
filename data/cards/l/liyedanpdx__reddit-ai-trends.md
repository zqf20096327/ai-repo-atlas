# liyedanpdx/reddit-ai-trends

⭐ 878 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit AI 社区并生成中英文趋势日报的工具**

通过 Reddit 官方 API 采集多个 AI 相关子版块的帖子，调用 Groq 或 OpenRouter 提供的 LLM 分析并总结讨论内容，按年/月/日目录生成英文与中文趋势报告，包含每日热点、周趋势对比、月度技术演进等。支持图片视觉模型分析、YouTube 字幕提取、Firecrawl 网页摘要、评论去机器人过滤等可选增强功能，所有增强数据缓存到 MongoDB 以降低 API 成本。提供 Docker Compose 部署或手动 pip 安装运行，支持定时生成报告。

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

- 扫描英文与中文 AI 社区，生成双语日报并自动更新 README 链接
- 支持多 LLM 提供方（Groq/OpenRouter）及视觉模型（Qwen-VL、Gemini）分析帖子图片
- YouTube 字幕、Firecrawl 网页摘要、评论集成等可选增强功能
- 数据库缓存增强结果以减少 API 调用

## 适用场景

- 每天自动追踪 AI 社区的热门新话题
- 对比历史数据发现新兴技术趋势
- 生成中英文两份趋势报告供团队阅读

## 场景标签

`工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-26", "2026-11-29"]
    y-axis "stars" 870 --> 879
    line [871, 872, 871, 873, 874, 875, 876, 878, 878]
```

2026-10-27 871 → 2026-11-29 878（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2ae88d2e5fbd` · [字段定义](../../DATASET.md)*
