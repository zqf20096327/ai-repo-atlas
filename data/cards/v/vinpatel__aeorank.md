# vinpatel/aeorank

⭐ 24 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vinpatel/aeorank) · [官网](https://aeorank.dev) · 个人维护

**为网站生成 AI 可读文件与 AEO 可见性评分的 CLI 工具**

AEOrank 提供 CLI、GitHub App 与 GitHub Action 三种使用方式：扫描任意 URL，按 12 个维度（llms.txt、schema.org 标记、内容结构、AI 爬虫访问等）输出 0–100 评分，并生成 8 个 AI 可读文件（llms.txt、llms-full.txt、CLAUDE.md、schema.json、robots-patch.txt、faq-blocks.html、citation-anchors.html、sitemap-ai.xml）。面向需要被 AI 搜索引擎抓取理解的网站开发者。提供 11 个框架插件（Next.js/Astro/Nuxt 等）与实验性托管 Dashboard；Action 可在 robots.txt 屏蔽 GPTBot 等爬虫时使 PR 检查失败。npm 发布版本为 0.1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描 URL 并按 12 个维度输出 0–100 评分（llms.txt/schema.org/内容结构为高权重）
- 生成 8 个 AI 可读文件（llms.txt、CLAUDE.md、schema.json、robots-patch.txt 等）
- 提供 11 个框架插件与 GitHub Action/App 两种 CI 集成方式
- MIT 许可，CLI 免费无账户限制

## 适用场景

- 扫描自己的网站，查看 AI 引擎抓取视角下的可见性评分与改进建议
- 在 CI 中设置 PR 检查，robots.txt 屏蔽 GPTBot 时使检查失败
- 用框架插件一键为 Next.js/Astro 等站点生成 llms.txt 等 AI 可读文件

## 场景标签

 · 领域:开发者工具/网站优化

## 证据(README 行号)

> L20: npx aeorank-cli@0.1.1 scan https://your-site.com
> L83: |**high**|llms.txt, schema.org markup, content structure|
> L114:  Next.js

## 星数曲线

```mermaid
xychart-beta
    title "vinpatel/aeorank 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 24, 24]
```

2026-11-27 20 → 2026-12-26 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bb121e2f4252` · [字段定义](../../DATASET.md)*
