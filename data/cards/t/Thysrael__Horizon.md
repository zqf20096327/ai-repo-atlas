# Thysrael/Horizon

⭐ 17,840 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**AI 新闻雷达：聚合多源信息生成每日中英文简报**

个人资讯聚合流水线：从 Hacker News、RSS、Reddit、Telegram、X、GitHub、OpenBB、GDELT、Google News 等来源抓取内容，经 AI 评分（0–10 规则打分）、阈值过滤、话题去重与配额平衡后，按 Processing Profiles 定义的编辑规则富化为本地化简报，可发布到 GitHub Pages 或推送至邮件、飞书、钉钉、Slack、Discord、微信等渠道。支持 MCP 供 AI 助手调用各阶段，也可通过 Node.js 安装的 Agent Skill 交由助手配置运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 类来源聚合 + profile 驱动的评分/去重/配额流水线
- 内置 tech-news、tech-blog、finance-news 等 5 种编辑 profile，复制 Markdown 文件即可自定义
- 多渠道投递：GitHub Pages、SMTP/IMAP 邮件订阅、飞书/Lark、钉钉、Slack、Discord、微信 iLink Bot
- 支持 CLI 全流程运行，或经 MCP 在 AI 助手中调用单阶段

## 适用场景

- 每天自动收到按自己兴趣筛选的中英文新闻简报
- 把技术资讯推送到飞书/微信群供订阅阅读
- 用 AI 助手帮自己配置订阅源和自定义 profile
- 通过 GitHub Actions 定时生成并发布简报站点

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L56: Good reads are scattered across feeds, forums, and timelines, while your attention is finite. Horizon collects, fil
> L85: **Profiles define editorial treatment; `config.json` holds your personal preferences.** Each collected item routes 
> L141: The interactive wizard asks about your interests (e.g. `"LLM inference"`, `"嵌入式"`, `"web security"`) and generates

## 星数曲线

```mermaid
xychart-beta
    title "Thysrael/Horizon 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 14890 --> 18108
    line [15158, 15178, 15193, 15414, 15486, 15564, 15633, 15669, 15728, 15746, 15775, 15843, 15860, 15887, 15904, 15931, 15939, 15944, 16025, 16053, 16062, 16086, 16122, 16150, 16355, 16834, 17840]
```

2026-11-27 15,158 → 2026-12-26 17,840（+2,682）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `217bea7c3ce4` · [字段定义](../../DATASET.md)*
