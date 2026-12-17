# liyedanpdx/reddit-ai-trends

⭐ 879 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动抓取 Reddit AI 社区并生成中英文趋势日报的工具**

通过 Reddit 官方 API 采集 AI 相关子版块的中英文帖子，调用 LLM（Groq/OpenRouter）分析讨论并生成每日趋势报告，输出当日要点、周度对比、月度技术演进等内容。支持图片视觉模型分析、YouTube 转录摘要、网页内容抓取（Firecrawl）、社区评论整合与机器人过滤；所有富化数据入库缓存以减少 API 调用，报告按年/月/日目录存放。需自备 Reddit API 凭据与 LLM API key，依赖 MongoDB 持久化，提供 Docker Compose 部署与手动 pip 运行两种方式。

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

- 中英文双语报告生成，覆盖多个 AI 子版块
- 多模态富化：Qwen-VL/Gemini 图片分析、YouTube 转录、Firecrawl 网页摘要
- 数据库缓存所有富化结果以降低 API 成本
- Docker Compose 部署，支持定时生成与 README 报告链接自动更新

## 适用场景

- 每天自动生成一份 AI 社区热点日报
- 追踪某项 AI 技术在 Reddit 上的讨论趋势
- 发现小众 AI 社区中被忽视的讨论话题

## 场景标签

`工作流自动化` `网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L14: - **Real-time AI Trend Monitoring**: Track emerging AI technologies, discussions, and breakthroughs as they happen
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-17"]
    y-axis "stars" 875 --> 881
    line [876, 878, 879, 880, 877, 879, 879]
```

2026-11-18 876 → 2026-12-17 879（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f034ea72172d` · [字段定义](../../DATASET.md)*
