# liyedanpdx/reddit-ai-trends

⭐ 879 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/liyedanpdx/reddit-ai-trends) · 个人维护 · 中文 README

**扫描中英文 AI 社区，自动生成每日趋势报告**

自动化趋势监控工具：通过 Reddit 官方 API 抓取多个 AI 相关子版块帖子，调用 Groq 或 OpenRouter 提供的 LLM（如 DeepSeek）分析讨论并生成每日/每周/每月趋势报告，支持中英文双语输出。可选用视觉模型（Qwen-VL、Gemini）分析帖子图片，抓取 YouTube 字幕与网页内容做摘要。所有增强数据落库缓存以减少 API 调用，报告按年/月/日目录存储并自动更新 README 链接。需自备 Reddit API 凭据与 LLM API key，提供 Docker Compose 部署与手动 pip 运行两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双语（英文/中文）趋势报告生成，按年/月/日组织存储
- 图像分析、YouTube 字幕提取、网页摘要等可选内容增强
- 数据库缓存所有增强数据以减少 API 成本
- 监控子版块、抓取量、生成时间、模型参数均可配置

## 适用场景

- 每日自动追踪 Reddit AI 社区的热门话题
- 对比历史数据发现新兴技术趋势
- 同时监控中英文 AI 社区讨论

## 场景标签

`数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Automatically generate trend reports from AI-related Reddit communities, supporting both English and Chinese languag
> L23: - **Multiple LLM Providers**: Supports both Groq and OpenRouter APIs

## 星数曲线

```mermaid
xychart-beta
    title "liyedanpdx/reddit-ai-trends 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 875 --> 881
    line [876, 878, 879, 880, 877, 879, 879]
```

2026-11-19 876 → 2026-12-18 879（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `82c5c13d31c3` · [字段定义](../../DATASET.md)*
