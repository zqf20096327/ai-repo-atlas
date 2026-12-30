# vinpatel/aeorank

⭐ 24 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vinpatel/aeorank) · [官网](https://aeorank.dev) · 个人维护

**扫描网站 AI 可见性的 CLI：0-100 打分并生成 8 个 AI 可读文件**

面向站长与开发者的 AEO 扫描工具：对任意 URL 跑 36 个确定性维度（按 5 大支柱加权），输出 0-100 分与逐维度 JSON 报告，并生成 llms.txt、CLAUDE.md、schema.json、robots-patch.txt 等 8 个 AI 可读文件。提供 CLI、GitHub App（PR Check）与 GitHub Action 三种用法，Action/App 可在 GPTBot 等 AI 爬虫被封禁时使 PR 失败。附 11 个框架插件与实验性 SaaS 仪表盘；不承诺引用结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 36 个确定性维度按 5 支柱加权评分（权重合计 100）
- 生成 llms.txt、llms-full.txt、CLAUDE.md、schema.json 等 8 个文件
- CLI --fail-on-crawler-block / GitHub Action 在 GPTBot、ClaudeBot 等被封禁时使构建失败
- 提供 Next.js、Astro、Nuxt 等 11 个框架插件与 compare 命令对比两次扫描

## 适用场景

- 上线前检查网站对 AI 爬虫的可抓取性与可解析性
- 在 CI/PR 流程中设置 AEO 分数与爬虫封禁门槛
- 为 Next.js/Astro 等站点批量生成 llms.txt 与结构化数据
- 优化前后用 compare 对比两次扫描的分数变化

## 场景标签

 · 领域:开发者工具/网站优化

## 证据(README 行号)

> L29: More people now find answers in ChatGPT, Perplexity, Claude and Google AI Overviews instead of a list of links. Tho
> L35: Profound, Peec, Otterly, Scrunch, and Athena are **closed monitoring SaaS** (prompt tracking, brand mentions), typi
> L97: |`llms.txt`|Site summary for LLM crawlers (llmstxt.org spec). Agent-docs hygiene, not a citation guarantee.|

## 星数曲线

```mermaid
xychart-beta
    title "vinpatel/aeorank 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-30"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 24, 24]
```

2026-12-01 20 → 2026-12-30 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `b5a33d76bacd` · [字段定义](../../DATASET.md)*
