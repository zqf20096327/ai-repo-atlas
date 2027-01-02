# liyedanpdx/reddit-ai-trends

⭐ 883 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护

**扫描 Reddit AI 社区并用 LLM 生成每日双语趋势报告**

自动化趋势报告系统：通过 Reddit 官方 API 抓取中英文 AI 相关 subreddits 的帖子，调用 Groq 或 OpenRouter 的 LLM 分析讨论内容，生成包含当日要点、周趋势对比、月度技术演进的报告，按年/月/日目录存储并自动更新 README 链接。支持可选的内容增强（Qwen-VL/Gemini 图像分析、YouTube 字幕提取、Firecrawl 网页抓取、评论整合），所有增强数据有数据库缓存以减少 API 调用。需自行配置 Reddit API 凭证与 LLM API key，MongoDB 用于持久化。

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

- 中英文双语趋势报告，支持定时（如每 24 小时）生成
- 多 LLM 接入：Groq 与 OpenRouter（含 DeepSeek、Gemini、Qwen 等模型）
- 可选增强：图像分析、YouTube 字幕总结、网页内容抓取、评论整合与机器人过滤
- Docker Compose 部署与 MongoDB 持久化，数据库缓存降低 API 成本

## 适用场景

- 每天自动追踪 AI 社区的热点讨论与新兴技术
- 生成中英文双语的 AI 趋势日报供团队阅读
- 对比历史数据发现跨社区的上升趋势

## 场景标签

`网页抓取` `工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 876 --> 884
    line [880, 877, 879, 880, 881, 882, 883, 883]
```

2026-12-04 880 → 2027-01-02 883（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `10cc8eec6c44` · [字段定义](../../DATASET.md)*
