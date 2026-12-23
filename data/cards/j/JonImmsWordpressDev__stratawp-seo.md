# JonImmsWordpressDev/stratawp-seo

⭐ 40 · PHP · GPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/JonImmsWordpressDev/stratawp-seo) · [官网](https://stratawpseo.com) · 个人维护

**WordPress SEO 插件：AI 内容生成、技术 SEO 与 AI 引用追踪**

一个免费 WordPress 插件，包含四个部分：基于自带 API key 的站点感知博客文章生成（含内链、FAQ schema、语音档案、成本跟踪）；技术 SEO 套件（sitemap、重定向、schema @graph、审计、爬虫）；AEO 层（AEO 打分、动态 llms.txt、15 种 AI 爬虫管理、AI 引用与转介分析）；自动化层（月度预算上限、内容衰减监控、主题建议）。可替换 Yoast/Rank Math，也可与之共存（检测到时自动停用 schema/meta 输出）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商 AI 内容生成（Anthropic/OpenAI/Google/xAI），模型列表每日从各家 API 动态发现
- 4 维 AEO 打分与动态 llms.txt，管理 15 种已知 AI 爬虫的 robots.txt 访问
- crawl→visit→citation 漏斗：AI 爬虫抓取、AI 转介访问、ChatGPT/Claude/Gemini/Grok 引用检测
- Autopilot Guardian 以月度预算上限控制 AI 支出

## 适用场景

- 用自带 key 让 WordPress 站点自动生成并优化博客文章
- 追踪内容是否被 AI 回答引擎引用并分析 AI 来源流量
- 一站式管理 sitemap、重定向与 schema 结构化数据
- 从 Yoast 或 Rank Math 一键迁移 SEO 设置

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L28: StrataWP SEO is four products in one plugin:
> L30: 1. **An AI content engine** — site-aware blog posts (Anthropic, OpenAI, Google, xAI) with internal linking, FAQ sch
> L32: 3. **A complete technical SEO suite** — XML sitemaps, redirect manager, breadcrumbs, a unified schema.org `@graph` 

## 星数曲线

```mermaid
xychart-beta
    title "JonImmsWordpressDev/stratawp-seo 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-04", "2026-12-23"]
    y-axis "stars" 39 --> 42
    line [40, 41, 40, 40]
```

2026-11-24 40 → 2026-12-23 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9a00b5638c80` · [字段定义](../../DATASET.md)*
