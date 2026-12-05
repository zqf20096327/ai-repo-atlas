# liyedanpdx/reddit-ai-trends

⭐ 880 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**自动扫描 Reddit AI 社区生成每日双语趋势报告**

通过 Reddit 官方 API 定时采集 AI 相关英文与中文子版块帖子，用 LLM（Groq/OpenRouter 接入的 DeepSeek、Gemini、Qwen 等模型）分析帖子、总结讨论并生成每日趋势报告，输出含当日要点、周趋势对比、月度技术演进的报告文件。支持图像分析（视觉模型）、YouTube 字幕提取、网页抓取总结（Firecrawl）等可选富化功能，数据经 MongoDB 持久化并做数据库缓存以降低 API 成本。Docker Compose 部署或手动 pip 运行，报告按年/月/日目录组织。需自备 Reddit API 凭据与 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多子版块采集，生成英文与中文双语日报
- 可选富化：视觉模型图像分析、YouTube 字幕、Firecrawl 网页总结
- 支持 Groq 与 OpenRouter 多种 LLM 模型
- 数据库缓存与 MongoDB 持久化，按年月日存档

## 适用场景

- 每天自动追踪 AI 领域热议话题
- 对比中英文社区发现新兴技术趋势
- 留存历史报告做长期技术演进分析

## 场景标签

 · 领域:信息聚合/舆情监控

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 870 --> 881
    line [872, 871, 873, 874, 875, 876, 878, 879, 880, 880]
```

2026-11-02 872 → 2026-12-05 880（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `118ab7e3ae26` · [字段定义](../../DATASET.md)*
