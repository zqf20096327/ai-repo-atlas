# petar-nauka/ai-visibility-skill

⭐ 10 · Python · MIT · 推送 2026-08-02 · [GitHub](https://github.com/petar-nauka/ai-visibility-skill) · 个人维护

**给品牌主做 AEO 审计：测量各家 AI 助手是否推荐你的品牌**

一个 Claude Skill 加 CLI 工具集，用于测量 ChatGPT、Claude、Gemini、Perplexity、Copilot 等助手在回答买家提问时是否提及用户品牌：将买家真实问题发给多个助手，对每条答案打分，输出可见性百分比、份额对比、排名位置、模型描述语句及逐月趋势；诊断环节做根因分析（覆盖度/一致性/具体度），修复环节提供 19 种 AI 爬虫的 robots.txt 审计、JSON-LD 与 llms.txt 生成、GA4 正则等。本地运行，无账号无数据库，仅用 Python 标准库，自动采集需配置 OpenRouter key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对多个 AI 助手答案打分，输出可见性%、份额对比与排名位置
- 19 种 AI 爬虫的 robots.txt 访问审计与七项 AEO 逐页评分
- JSON-LD（Organization/FAQPage/Article/Product）与 llms.txt 生成器
- 保加利亚语与英语情感词表内置，其他语言可扩展词库

## 适用场景

- 检查 ChatGPT 等助手回答买家提问时是否推荐我的网站
- 诊断为什么竞品在 AI 推荐列表中胜出并获取修复清单
- 审计网站对 AI 爬虫的访问配置并生成 llms.txt

## 场景标签

 · 领域:营销/SEO 与 AI 可见性监测

## 证据(README 行号)

> L3: A Claude Skill that measures whether AI assistants recommend your brand — and
> L15: Free, self-hosted, no account, no database. Python standard library only.

## 星数曲线

```mermaid
xychart-beta
    title "petar-nauka/ai-visibility-skill 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-07"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-07 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 low · 依据 README sha `35d3e018a1a5` · [字段定义](../../DATASET.md)*
