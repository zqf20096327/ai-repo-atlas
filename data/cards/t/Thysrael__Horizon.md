# Thysrael/Horizon

⭐ 16,355 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**AI 新闻雷达：聚合多源信息生成中英文每日简报**

个人化的新闻聚合管线：从 RSS、Hacker News、Reddit、Telegram、X、GitHub、OpenBB、GDELT 等来源抓取内容，按用户自定义的 profile（评分标准与输出要求）由 LLM 打分、过滤、去重与加工，生成分组的中英文 Markdown 简报，可发布到 GitHub Pages 或通过邮件、飞书/Lark、钉钉、Slack、Discord、微信 webhook 投递。支持 CLI 运行或通过 MCP 供 AI 助手调用各阶段，也可用 npx 安装的 Agent Skill 让助手配置与运行。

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

- Profile 机制：为不同内容类型定义各自的评分标准、阈值与输出要求
- 聚合 10 类来源，含社区评论抓取与网页全文抽取（trafilatura）
- 交互式向导 horizon-wizard 根据兴趣自动生成配置
- 支持 MCP Server 与 Agent Skill，可由 AI 助手配置和运行管线

## 适用场景

- 每天自动收到按个人兴趣打分排序的中英文新闻简报
- 将技术博客、财经资讯按不同需求分别加工推送
- 用飞书/微信/邮件接收定时简报并追踪社区讨论

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L26: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 构建你专属的 AI 新闻雷达
> L60: - **📡 Bring Your Sources Together** — Follow RSS, Hacker News, Reddit, Telegram, X, GitHub, financial news, and mor
> L85: **Profiles define the treatment; runtime settings reflect your reading preferences.** Each item routes to one profi

## 星数曲线

```mermaid
xychart-beta
    title "Thysrael/Horizon 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 14925 --> 16485
    line [15055, 15138, 15158, 15178, 15193, 15414, 15486, 15564, 15633, 15669, 15728, 15746, 15775, 15843, 15860, 15887, 15904, 15931, 15939, 15944, 16025, 16053, 16062, 16086, 16122, 16150, 16355]
```

2026-11-25 15,055 → 2026-12-24 16,355（+1,300）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `06a7fbb6f445` · [字段定义](../../DATASET.md)*
