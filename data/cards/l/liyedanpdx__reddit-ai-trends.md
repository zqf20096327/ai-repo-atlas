# liyedanpdx/reddit-ai-trends

⭐ 879 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit AI 社区并生成中英文趋势报告的工具**

通过 Reddit 官方 API 采集多个 AI 相关子版块的帖子和评论（含机器人过滤），调用 LLM（Groq/OpenRouter）生成每日趋势报告，含当日要点、周度对比、月度技术演进等栏目。支持可选的增强功能：Qwen-VL/Gemini 视觉模型分析帖子图片、YouTube 视频字幕提取与摘要、Firecrawl 网页抓取摘要，所有增强数据均入库缓存以降低 API 成本。报告按年/月/日目录存放，支持 Docker 部署与定时生成，数据持久化使用 MongoDB。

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

- 中英文双语 AI 社区趋势监控与每日报告生成
- 可选图像分析（Qwen-VL/Gemini）、YouTube 字幕、Firecrawl 网页摘要等增强器
- 数据库缓存增强数据以减少 API 调用
- Docker Compose 部署，支持按 24 小时间隔定时生成

## 适用场景

- 每天自动追踪多个 AI 子版块的热点话题
- 生成中英文双语的 AI 领域趋势报告归档
- 对比历史数据发现新兴技术讨论模式

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-19"]
    y-axis "stars" 875 --> 881
    line [876, 878, 879, 880, 877, 879, 879]
```

2026-11-20 876 → 2026-12-19 879（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bfdec77f03cd` · [字段定义](../../DATASET.md)*
