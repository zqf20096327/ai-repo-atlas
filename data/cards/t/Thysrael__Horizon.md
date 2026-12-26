# Thysrael/Horizon

⭐ 19,318 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**个人 AI 新闻雷达：聚合多源信息生成中英每日简报**

Python 编写的新闻聚合与简报生成流水线：从 RSS、Hacker News、Reddit、Telegram、X、GitHub、Google News 等 10 类来源抓取内容，经 0-10 评分、阈值过滤、话题去重与配额平衡，再按可自定义的 Processing Profiles（Markdown 提示词）生成本地化简报。支持通过 CLI 运行、AI 助手经 MCP 调用各阶段，或安装为 Claude Code/Codex/OpenCode/OpenClaw 的 Agent Skill。输出推送至 Markdown 归档、GitHub Pages、邮件、微信及飞书/钉钉等 webhook。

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

- 10 类信息源聚合，含 RSS/Atom 全文提取
- Profile 机制：每类内容独立评分细则与输出结构
- 多渠道投递：GitHub Pages、邮件订阅、微信、飞书/钉钉/Slack webhook
- MCP 工具与 Agent Skill 两种 AI 助手接入方式

## 适用场景

- 把分散的 RSS、Hacker News、Reddit 关注聚合为每日简报
- 为技术资讯、工程博客、财经新闻分别定制阅读口径
- 通过微信或邮件定时收到中英文个性化摘要

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L30: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 构建你专属的 AI 新闻雷达
> L91: **Profiles define editorial treatment; `config.json` holds your personal preferences.** Each collected item routes 
> L66: - **📡 Bring Your Sources Together** — Follow RSS, Hacker News, Reddit, Telegram, X, GitHub, financial news, and mor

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `146531b260e8` · [字段定义](../../DATASET.md)*
