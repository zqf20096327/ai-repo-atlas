# hatimhtm/LeadSniper

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-10-17 · [GitHub](https://github.com/hatimhtm/LeadSniper) · [官网](https://github.com/hatimhtm/LeadSniper#-quick-start) · 个人维护

**给自由职业者的 AI 获客引擎：抓取线索并起草触达文案**

输入一个细分行业+城市，引擎查询 Google Places 获取本地商户线索，用 Playwright 爬取其网站，按 23 个因子（网站存在性、HTTPS、SEO、社媒、Core Web Vitals、评分等）加权算出 0-100 机会分，再由 Gemini 为每条线索起草 cold_email、whatsapp_dm、linkedin_dm 三种文案。架构为本地 CLI 爬虫 + Next.js 仪表盘 + Supabase 实时管道；另含面向 B2B 初创的 Profile 模式，带搜索接地校验、SMTP 邮箱探测与 QA 门禁。本地运行，API key 不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 因子 0-100 机会评分，无网站线索得满分网页因子
- Gemini 按每条线索起草三种渠道文案，可自定义提示词重生成
- 双 Google Places key 轮换应对配额错误，Supabase 实时流式推送
- Profile 模式带对抗性 refute 校验、SMTP 探测与审计导出（xlsx+audit.json）

## 适用场景

- 为我的自由职业服务按城市批量找本地潜在客户
- 自动生成引用线索网站具体问题的个性化开发/SEO 触达邮件
- 按买家画像批量寻找并验证融资中的初创公司联系方式

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L12:  An AI lead-generation engine for freelancers. Hand it a niche + a city; it queries Google Places, crawls each lead
> L25: Cold outreach for freelance work usually breaks down at the same two places: **finding the right businesses** (the 
> L36: |**Multi-channel drafts**|Gemini drafts a `cold_email`, a `whatsapp_dm`, and a `linkedin_dm` per lead. Tone + servi

## 星数曲线

```mermaid
xychart-beta
    title "hatimhtm/LeadSniper 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cb8323a89b1b` · [字段定义](../../DATASET.md)*
