# liyedanpdx/reddit-ai-trends

⭐ 877 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit AI 社区并生成中英文趋势日报的工具**

基于 Reddit 官方 API 抓取多个 AI 相关子版块内容，调用 Groq 或 OpenRouter 接入的 LLM 分析帖子并生成中英文趋势报告，内容涵盖当日要点、周度对比与月度技术演进。除文本外还支持 Qwen-VL/Gemini 等视觉模型分析帖子图片、提取 YouTube 视频转录、经 Firecrawl 抓取网页摘要，评论集成带机器人过滤。所有增强数据落库缓存以减少 API 调用，报告按年/月/日目录组织，需自行配置 Reddit API 凭据与 LLM API key。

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

- 扫描英文与中文 AI 社区，生成每日趋势排名报告
- 支持图片分析（Qwen-VL/Gemini）、YouTube 转录、网页抓取摘要（Firecrawl）等多模态增强
- Groq 与 OpenRouter 双通道 LLM 接入，模型可配置
- Docker Compose 部署，MongoDB 持久化与数据库级缓存

## 适用场景

- 每天自动生成 AI 社区热点报告供团队阅读
- 追踪新兴 AI 技术讨论并对比历史趋势
- 监控小众社区里容易被忽略的技术讨论

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-15"]
    y-axis "stars" 875 --> 881
    line [876, 878, 879, 880, 877, 877]
```

2026-11-16 876 → 2026-12-15 877（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `00ac485cd1e0` · [字段定义](../../DATASET.md)*
