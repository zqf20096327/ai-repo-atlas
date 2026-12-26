# geohi-ai/geohi

⭐ 7 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/geohi-ai/geohi) · [官网](https://geohi.ai) · 组织维护 · 中文 README

**自托管 GEO 平台：跟踪品牌在 AI 搜索答案中的提及与引用**

GeoHi 是一个可自托管的生成式引擎优化（GEO）平台，面向品牌与营销团队。它向启用的 AI 渠道发送客户问题，采集模型回答并测量可见性、提及率、答案位置、引用覆盖率等指标；从品牌网站生成 GEO prompt 建议与内容优化草稿，运行网站 GEO 检查并生成 llms.txt 草稿，支持手动或定时采集、快照对比。应用记录存储在自配的 PostgreSQL 中，也提供 ingestion API 供外部采集器提交观测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 适配 8 类 AI 渠道：ChatGPT 兼容、Claude、Gemini、Grok、Perplexity、Google AI Overviews、DeepSeek、豆包
- 测量可见性、提及率、答案位置、引用覆盖与 prompt 覆盖指标
- 支持手动/定时采集、快照对比与 ingestion API 接入外部采集器
- 提供 Docker Compose 与 PM2 两种部署方式

## 适用场景

- 跟踪品牌在 ChatGPT/Perplexity 等 AI 回答中的提及与引用情况
- 对未提及品牌的 prompt 生成内容优化草稿
- 为网站生成 llms.txt 草稿并做 GEO 检查
- 在自有基础设施中私有化部署并保留数据控制权

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: GeoHi is a lightweight, self-hostable platform for **Generative Engine Optimization (GEO)** and AI search visibility
> L32: ## Supported AI channels
> L55: GeoHi is a Nuxt 3 application with a PostgreSQL database.

## 星数曲线

```mermaid
xychart-beta
    title "geohi-ai/geohi 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-13 5 → 2026-12-26 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5078f7f087dc` · [字段定义](../../DATASET.md)*
