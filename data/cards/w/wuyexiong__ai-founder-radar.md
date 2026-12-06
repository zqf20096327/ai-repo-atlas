# wuyexiong/ai-founder-radar

⭐ 4 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/wuyexiong/ai-founder-radar) · [官网](https://radar.aibuildon.com) · 个人维护 · 中文 README

**面向独立开发者的每日 AI 创业信号雷达**

一个 Next.js 15 + Supabase 构建的信号聚合站点：每日两次通过 GitHub Actions 定时扫描 8 个海外信息源（TrustMRR、App Store、Product Hunt、Hacker News、GitHub Trending、Indie Hackers、Acquire.com、Reddit），去重并按 1.0–10.0 商业可行性打分，再由 AI 引擎将原始帖子蒸馏为目标用户、变现数据、可复制打法三个维度，并以英/简中/繁中/日四语发布静态归档页。无 API key 时可回退到内置的本地数据集运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日两次并行采集 8 个海外信号源并自动去重打分
- AI 蒸馏为「是什么/变现/独立打法」三维度结构化条目
- 英、简中、繁中、日四语同步发布，含 hreflang 与 JSON-LD
- 多后端回退：Gemini API、OpenAI 兼容端点或本地 MLX/Ollama

## 适用场景

- 作为独立开发者追踪有真实 MRR 数据的 Micro-SaaS 案例
- 每日花几分钟浏览用户痛点寻找可复制的切入点
- 自部署一份多语言创业情报站点并接收每日邮件简报

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L26: 1. **Zero Benchmark Fluff, Pure Commercial Signal** — Automatically filters out toy demos, unmonetized hobby repos,
> L53:   Collectors --> Distiller["🧠 AI Commercial Lens (EN / ZH / ZH-TW / JA)"]
> L62: - **AI Distillation Engine**: Multi-provider fallback supporting Google Gemini API (free-tier Flash-Lite / Flash ro

## 星数曲线

```mermaid
xychart-beta
    title "wuyexiong/ai-founder-radar 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-06 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c78badb312a5` · [字段定义](../../DATASET.md)*
