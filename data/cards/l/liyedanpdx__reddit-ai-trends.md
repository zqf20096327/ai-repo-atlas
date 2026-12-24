# liyedanpdx/reddit-ai-trends

⭐ 881 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**面向 AI 从业者的 Reddit AI 趋势自动监测报告工具**

通过 Reddit 官方 API 抓取中英文 AI 相关社区帖子，调用 LLM（经 Groq 或 OpenRouter 接入）分析帖子内容，生成每日趋势报告，包含当日要点、周趋势对比、月度技术演进等结构，按年/月/日目录存储并自动更新 README 链接。支持图片视觉分析、YouTube 字幕提取、网页内容抓取等可选富化步骤，全部带数据库缓存以减少 API 调用，通过 Docker Compose 或 Python 脚本定时运行，数据持久化到 MongoDB。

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

- 中英文双语社区抓取与双语报告生成
- 多模型接入：Groq 与 OpenRouter，含 Qwen-VL、Gemini 视觉分析
- 数据库缓存所有富化结果以降低 API 成本
- Docker Compose 部署与定时报告生成

## 适用场景

- 每天自动追踪 Reddit 上 AI 领域的热门讨论
- 生成中英文双语的 AI 趋势日报
- 监控小众 AI 社区中被忽视的独特讨论

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8c5fdf36a310` · [字段定义](../../DATASET.md)*
