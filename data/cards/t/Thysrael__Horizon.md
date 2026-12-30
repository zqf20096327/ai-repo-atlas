# Thysrael/Horizon

⭐ 23,657 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**面向个人用户的 AI 新闻雷达：聚合信息源并生成每日简报**

Horizon 是一个个人新闻聚合工具：从 RSS、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等十余种信息源采集内容，按 Processing Profile 的评分规则打分、阈值过滤、话题去重与配额平衡后，生成中英文每日简报。分发渠道包括 Markdown 存档、GitHub Pages 站点、SMTP/IMAP 邮件订阅、飞书/钉钉/Slack/Discord webhook 推送及微信 iLink Bot。支持通过 CLI 全流程运行，或通过 MCP 让 AI 助手调用单个阶段，也提供可由 Claude Code、Codex 等助手安装的 Agent Skill。配置通过交互式向导生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 10+ 信息源（RSS/HN/Reddit/Telegram/X/Bluesky/GitHub/OpenBB/GDELT 等）
- Profile 机制：0-10 评分规则、阈值过滤、去重与分类配额
- 多渠道分发：GitHub Pages、邮件订阅、飞书/钉钉/Slack/Discord webhook、微信 iLink Bot
- 提供 MCP 工具与 Agent Skill，可由 AI 助手安装与调度

## 适用场景

- 每天自动生成一份中英文科技/AI 新闻简报
- 按自己的兴趣规则筛选并去重多个信息流
- 将简报推送到微信或飞书群
- 用 AI 助手代为配置信息源和调度每日运行

## 场景标签

 · 领域:信息聚合/个人工具

## 证据(README 行号)

> L59: Good reads are scattered across feeds, forums, and timelines, while your attention is finite. Horizon collects, fil
> L89: **Profiles define editorial treatment; `config.json` holds your personal preferences.** Each collected item routes 
> L27: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 构建你专属的 AI 新闻雷达

## 星数曲线

```mermaid
xychart-beta
    title "Thysrael/Horizon 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 14590 --> 24481
    line [15414, 15486, 15564, 15633, 15669, 15728, 15746, 15775, 15843, 15860, 15887, 15904, 15931, 15939, 15944, 16025, 16053, 16062, 16086, 16122, 16150, 16355, 16834, 17840, 19318, 20786, 23657]
```

2026-12-01 15,414 → 2026-12-30 23,657（+8,243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e19befd2f361` · [字段定义](../../DATASET.md)*
