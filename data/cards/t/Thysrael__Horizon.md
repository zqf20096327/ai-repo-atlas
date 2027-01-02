# Thysrael/Horizon

⭐ 25,246 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**用 AI 帮你聚合、筛选新闻并生成中英每日简报**

个人信息聚合工具：从 Hacker News、RSS、Reddit、Telegram、X、GitHub 等十余个来源抓取内容，按可定制的 Processing Profiles（每类内容一套 0-10 评分标准与输出结构）执行评分、阈值过滤、话题去重与配额平衡，再经 AI 补充背景、历史上下文与社区讨论，生成中英双语 Markdown 简报，可发布到 GitHub Pages 或推送至邮件、微信、飞书等渠道。支持 CLI 全流程运行，或通过 MCP 供 AI 助手调用单个阶段；也可作为 Agent Skill 由 Claude Code 等助手安装配置。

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

- 十余个来源统一聚合：RSS/HN/Reddit/Telegram/X/GitHub/OpenBB/GDELT 等
- Profile 编辑规则：评分 rubric、阈值、去重、分类配额
- 多种投递渠道：GitHub Pages、SMTP/IMAP 邮件订阅、飞书/钉钉/Slack/Discord webhook、微信 iLink Bot
- 提供 MCP 工具与 Agent Skill，可由 AI 助手配置和运行

## 适用场景

- 把分散在多个平台的信息流收敛为每日精选简报
- 为不同类型内容（技术新闻/工程博客/财经）定制不同的筛选与写作标准
- 定时用 GitHub Actions 自动生成简报并推送到微信或邮件

## 场景标签

`AI 助手` `网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L59: Good reads are scattered across feeds, forums, and timelines, while your attention is finite. Horizon collects, fil
> L61: Your taste shapes both what you read and what you want out of it. Breaking news calls for "why it matters"; an engi
> L89: **Profiles define editorial treatment; `config.json` holds your personal preferences.** Each collected item routes 

## 星数曲线

```mermaid
xychart-beta
    title "Thysrael/Horizon 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14704 --> 25854
    line [15633, 15669, 15728, 15746, 15775, 15843, 15860, 15887, 15904, 15931, 15939, 15944, 16025, 16053, 16062, 16086, 16122, 16150, 16355, 16834, 17840, 19318, 20786, 23657, 24513, 24925, 24925]
```

2026-12-04 15,633 → 2027-01-02 24,925（+9,292）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `060315c51df2` · [字段定义](../../DATASET.md)*
