# Thysrael/Horizon

⭐ 24,513 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**给个人用户的多源 AI 新闻雷达：聚合打分去重生成每日简报**

聚合 RSS、Hacker News、Reddit、Telegram、X、GitHub 等 11 类信息源，按可自定义的 Processing Profile（0–10 评分细则、阈值过滤、话题去重、配额平衡）筛选内容，生成中英多语言 Markdown 每日简报，可发布到 GitHub Pages 或推送至邮件、微信、飞书/Lark、钉钉、Slack、Discord webhook。可经 CLI 完整运行管线，也可通过 MCP 供 AI 助手调用单个阶段；安装支持 npx skill 交给 Claude Code/Codex/OpenCode/OpenClaw 配置，或 uv/git clone 源码、Docker Compose 部署，支持 GitHub Actions 定时调度。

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

- 11 类信息源聚合（RSS/HN/Reddit/Telegram/X/Bluesky/Mastodon/GitHub/OpenBB/GDELT/Google News）
- Profile 编辑规则：0–10 评分、阈值、去重、总量与分类配额
- 多通道投递：GitHub Pages、SMTP/IMAP 邮件订阅、微信 iLink Bot、飞书/钉钉/Slack/Discord webhook
- 提供 MCP 工具与 Agent Skill，可由 AI 助手配置与调度

## 适用场景

- 每天自动生成一份按个人兴趣定制的多语言科技简报
- 把分散在论坛和订阅源里的内容统一去重后推送微信或邮箱
- 用 GitHub Actions 定时跑管线并发布每日简报站点

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L27: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 构建你专属的 AI 新闻雷达
> L89: **Profiles define editorial treatment; `config.json` holds your personal preferences.** Each collected item routes 

## 星数曲线

```mermaid
xychart-beta
    title "Thysrael/Horizon 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 14584 --> 25415
    line [15486, 15564, 15633, 15669, 15728, 15746, 15775, 15843, 15860, 15887, 15904, 15931, 15939, 15944, 16025, 16053, 16062, 16086, 16122, 16150, 16355, 16834, 17840, 19318, 20786, 23657, 24513]
```

2026-12-02 15,486 → 2026-12-31 24,513（+9,027）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `091358401626` · [字段定义](../../DATASET.md)*
