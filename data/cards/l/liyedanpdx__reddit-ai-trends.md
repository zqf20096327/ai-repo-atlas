# liyedanpdx/reddit-ai-trends

⭐ 883 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**用 LLM 分析 Reddit 社区并生成中英文 AI 趋势日报的工具**

通过 Reddit 官方 API 抓取多个 AI 相关子版块的帖子，调用 Groq 或 OpenRouter 的 LLM 进行总结与趋势对比，按年/月/日目录生成中英文日报，包含当日亮点、周度对比与月度技术演进。支持图片视觉分析（Qwen-VL、Gemini）、YouTube 转录摘要、网页内容抓取（Firecrawl）与评论整合，所有增强数据走数据库缓存以降低 API 成本。依赖 Reddit API 凭据与 LLM API key，通过 Docker Compose 或 pip 手动运行，可定时生成。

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

- 抓取多个 AI 子版块并生成按年月日组织的双语趋势报告
- 多 LLM 通道：Groq 与 OpenRouter（含 DeepSeek、Gemini、Qwen 等模型）
- 图片/YouTube/网页内容增强均可选且缓存入库以减少 API 调用
- Docker Compose 部署与定时任务（--interval 24）

## 适用场景

- 每天自动产出 AI 领域中英文趋势报告
- 对比历史数据发现新兴技术话题
- 整合小众社区的独特讨论避免遗漏

## 场景标签

`网页抓取` `AI 写作` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 876 --> 884
    line [878, 879, 880, 877, 879, 880, 881, 882, 883, 883]
```

2026-11-30 878 → 2026-12-29 883（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c7dc962a268a` · [字段定义](../../DATASET.md)*
