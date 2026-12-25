# Thysrael/Horizon

⭐ 16,834 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**AI 新闻雷达：聚合多源信息生成中英文每日简报**

个人信息聚合流水线：将 RSS、Hacker News、Reddit、Telegram、X、GitHub、金融新闻等来源汇入后，按 Processing Profile（可编辑的 Markdown 评分规则与输出结构）执行打分、阈值过滤、话题去重与配额平衡，再富化为本地化简报。支持历史简报检索与网络背景补充，输出 Markdown 并可发布到 GitHub Pages、邮件、微信、飞书等渠道。提供 CLI 全流程运行，也可通过 MCP 由 AI 助手调用各阶段，或以 Agent Skill 形式安装。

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

- 聚合 10 类来源：RSS/Atom、Hacker News、Reddit、Telegram、X、GitHub、OpenBB、GDELT、Google News
- Processing Profile 机制：0–10 评分标准、独立阈值、去重与配额，用 Markdown 定义无需改代码
- 多渠道投递：GitHub Pages、SMTP/IMAP 邮件订阅、飞书/钉钉/Slack/Discord webhook、微信 iLink Bot
- 支持 MCP 调用与 Claude Code/Codex/OpenCode/OpenClaw 的 Agent Skill 安装

## 适用场景

- 每天自动生成一份按自己兴趣定制的中英文新闻简报
- 把分散在信息流里的技术/金融/AI 内容按重要度筛选汇总
- 通过邮件或微信接收简报，在 GitHub Pages 上发布每日站点

## 场景标签

 · 领域:信息聚合/内容生成

## 证据(README 行号)

> L27: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 构建你专属的 AI 新闻雷达
> L86: **Profiles define editorial treatment; `config.json` holds your personal preferences.** Each collected item routes 
> L61: - **📡 Bring Your Sources Together** — Follow RSS, Hacker News, Reddit, Telegram, X, GitHub, financial news, and mor

## 星数曲线

```mermaid
xychart-beta
    title "Thysrael/Horizon 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14969 --> 17003
    line [15138, 15158, 15178, 15193, 15414, 15486, 15564, 15633, 15669, 15728, 15746, 15775, 15843, 15860, 15887, 15904, 15931, 15939, 15944, 16025, 16053, 16062, 16086, 16122, 16150, 16355, 16834]
```

2026-11-26 15,138 → 2026-12-25 16,834（+1,696）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bf3fd1711aec` · [字段定义](../../DATASET.md)*
