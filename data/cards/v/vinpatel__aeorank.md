# vinpatel/aeorank

⭐ 24 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/vinpatel/aeorank) · [官网](https://aeorank.dev) · 个人维护

**给网站做 AI 可见度体检的 CLI：12 维度评分并生成 8 个 AI 可读文件**

以 CLI 为核心的 AEO（答案引擎优化）扫描工具：对任意 URL 按 12 个维度（llms.txt、schema.org、AI 爬虫访问、E-E-A-T 等，按 high/medium/low 加权）输出 0–100 分及分项得分与建议，并生成 llms.txt、CLAUDE.md、JSON-LD、AI 版 robots/sitemap 等 8 个文件。提供三种使用方式：npx CLI、GitHub App 的零配置 PR Check（可在 GPTBot 等爬虫被封禁时使 Check 失败）、GitHub Action 的 CI 阈值门禁，另为 Next.js/Astro/Nuxt 等 11 个框架提供插件包，附带实验性托管 Dashboard（免费 1 站点 3 次/月，Pro $29）。MIT 许可，npm 发布版本 0.1.1。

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

- 12 维度加权评分（llms.txt、schema.org、AI 爬虫访问等）并输出 0–100 分
- 生成 8 个 AI 可读文件：llms.txt、llms-full.txt、CLAUDE.md、schema.json、robots-patch.txt 等
- GitHub App 零配置 PR Check，GPTBot/ClaudeBot/PerplexityBot/Google-Extended 被封禁时 Check 失败
- 11 个框架插件（Next.js/Astro/Nuxt/Remix/SvelteKit/Shopify 等）一键生成同套文件

## 适用场景

- 检查我的网站对 AI 搜索引擎爬虫是否可读、可引用
- 在 CI 里对 PR 做 AEO 评分门禁，爬虫被封就挂掉
- 给 Next.js/Nuxt 站点批量生成 llms.txt 等面向 LLM 的文件

## 场景标签

 · 领域:开发者工具/网站优化

## 证据(README 行号)

> L20: npx aeorank-cli@0.1.1 scan https://your-site.com
> L77: ## 12 dimensions (aeorank-cli@0.1.1)
> L95: |`llms.txt`|Site summary for LLM crawlers (llmstxt.org spec). Agent-docs hygiene, not a citation guarantee.|

## 星数曲线

```mermaid
xychart-beta
    title "vinpatel/aeorank 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-27"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 24, 24]
```

2026-11-28 20 → 2026-12-27 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7829104a4158` · [字段定义](../../DATASET.md)*
