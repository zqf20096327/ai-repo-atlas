# liyedanpdx/reddit-ai-trends

⭐ 877 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动生成中英文 Reddit AI 趋势日报的工具**

通过 Reddit Official API 抓取 AI 相关子版块帖子，调用 LLM（经 Groq 或 OpenRouter）分析、总结讨论并生成每日趋势报告，支持中英双语输出。增强功能包括视觉模型分析帖子图片、YouTube 视频转录总结、Firecrawl 网页内容抓取、评论集成与机器人过滤；所有增强数据走数据库缓存以减少 API 调用。以 Docker Compose 或手动运行 Python 脚本部署，需自备 Reddit API 凭据与 LLM API key，数据持久化依赖 MongoDB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描英文与中文 AI 社区，生成每日/每周/每月趋势报告
- 图像（Qwen-VL、Gemini）、YouTube 转录、网页抓取（Firecrawl）多种内容增强
- 数据库缓存增强结果以减少 API 成本
- 支持 Groq 与 OpenRouter 两种 LLM 接入通道

## 适用场景

- 每天自动追踪 Reddit 上 AI 领域的热门话题与新技术讨论
- 对比历史数据发现新兴趋势
- 同时关注中英文 AI 社区的差异化讨论

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 9 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10"]
    y-axis "stars" 872 --> 881
    line [873, 874, 875, 876, 878, 879, 880, 877, 877]
```

2026-11-11 873 → 2026-12-10 877（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fcea050593f5` · [字段定义](../../DATASET.md)*
