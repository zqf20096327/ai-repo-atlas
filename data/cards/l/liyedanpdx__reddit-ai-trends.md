# liyedanpdx/reddit-ai-trends

⭐ 883 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit 中英文 AI 社区生成每日趋势报告的工具**

通过 Reddit 官方 API 定时采集 AI 相关 subreddits 的帖子和评论，调用 LLM（经 Groq 或 OpenRouter）做摘要、讨论总结与趋势排名，按年/月/日目录生成中英文双语报告。支持帖子配图视觉分析（Qwen-VL/Gemini）、YouTube 视频转录摘要、网页正文抓取摘要（Firecrawl），所有增强数据入库缓存以减少 API 调用，数据存 MongoDB。部署依赖 Docker Compose 与 Reddit/LLM API 凭据，也可 pip 装依赖后手动运行或定时生成。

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

- 中英文双语 AI 社区趋势监控与每日热门排名
- 多模态内容增强：图片视觉分析、YouTube 转录、网页抓取摘要
- 数据库缓存所有增强结果以降低 API 成本
- 支持 Groq 与 OpenRouter 多模型，.env 可配置

## 适用场景

- 每天自动追踪 AI 领域新兴话题和技术讨论
- 对比周/月趋势数据发现正在升温的模式
- 监控小众 AI 社区里容易被忽略的深度讨论

## 场景标签

`网页抓取` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 876 --> 884
    line [878, 879, 880, 877, 879, 880, 881, 882, 883, 883]
```

2026-12-01 878 → 2026-12-30 883（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `646d8b391a93` · [字段定义](../../DATASET.md)*
