# kangraemin/ai-paper-digest

⭐ 13 · TypeScript · 推送 2026-12-25 · [GitHub](https://github.com/kangraemin/ai-paper-digest) · [官网](https://paper-digest.app) · 个人维护

**每日用 Claude 精选并双语摘要 AI/LLM 论文与社区帖的站点**

Next.js 构建的双语站点，自动从 arXiv、Hugging Face、Hacker News、Reddit 收集 AI 论文与社区内容，经 Claude Haiku 两级筛选（廉价模型先评分，每天最多 2 篇论文、10 条社区帖），再用单次调用同时生成韩英摘要，页面含一行要点、适用读者、如何应用等固定结构。通过网站、RSS、邮件、Slack 分发，含搜索、12 个主题页与趋势统计。需自备 Turso 数据库与 Anthropic API key 或 Claude Code 订阅，运行会消耗 API 费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Haiku 低成本初筛，三套评分规则，结果缓存 15 天
- 单次 JSON-schema 调用同时产出韩英两语摘要
- 截断/拒答响应报错，内容不足条目直接删除而非填充
- 站点、RSS、邮件、Slack 四种订阅渠道与 12 个主题页

## 适用场景

- 每天快速筛选值得读的 LLM 论文
- 部署一份自己的 AI 论文日报站点
- 以韩英双语跟踪 AI 研究与社区动态

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **A bilingual (English/Korean) site that picks the few AI papers and community posts worth a developer's time each d
> L33:   A["arXiv 100 · HF 40"] --> S1["Claude Haiku screen<br/>score ≥ 7, max 2"]
> L69: npx tsx scripts/summarize.ts            # summarize papers

## 星数曲线

```mermaid
xychart-beta
    title "kangraemin/ai-paper-digest 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `313a4a83bb80` · [字段定义](../../DATASET.md)*
