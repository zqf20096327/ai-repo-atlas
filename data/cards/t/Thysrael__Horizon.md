# Thysrael/Horizon

⭐ 20,786 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**个人 AI 新闻雷达：聚合多源信息生成每日中英文简报**

面向个人读者的信息聚合与简报生成工具：从 RSS、Hacker News、Reddit、Telegram、X、GitHub、财经新闻等十个来源采集内容，经 0-10 评分、阈值过滤、话题去重与配额平衡后，按 Processing Profiles 定义的编辑规则生成中英文 Markdown 简报，可发布至 GitHub Pages 或推送至邮件、微信、飞书/Lark、钉钉、Slack、Discord webhook。支持 CLI 全流程运行，或通过 MCP 从 AI 助手调用单阶段任务，也可作为 Agent Skill 由 Claude Code、Codex 等助手完成配置。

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

- 10 类来源聚合（RSS/HN/Reddit/Telegram/X/Bluesky/GitHub/OpenBB/GDELT/Google News）
- Processing Profiles 按内容类型定制评分标准与输出结构，纯 Markdown 配置无需改代码
- 多渠道投递：GitHub Pages、SMTP/IMAP 邮件订阅、微信 iLink Bot、多平台 webhook
- 支持 MCP 工具与 Agent Skill 两种 AI 助手集成方式

## 适用场景

- 每天自动生成一份按兴趣打分排序的中英文新闻简报
- 把分散在论坛、订阅源里的内容去重后集中阅读
- 将简报定时推送到微信/邮箱/飞书群
- 让 AI 助手代为配置来源或撰写自定义 profile

## 场景标签

 · 领域:资讯聚合/个人信息管理

## 证据(README 行号)

> L58: Good reads are scattered across feeds, forums, and timelines, while your attention is finite. Horizon collects, fil
> L87: **Profiles define editorial treatment; `config.json` holds your personal preferences.** Each collected item routes 
> L144: The interactive wizard asks about your interests (e.g. `"LLM inference"`, `"嵌入式"`, `"web security"`) and generates

## 星数曲线

```mermaid
xychart-beta
    title "Thysrael/Horizon 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 14877 --> 21323
    line [15414, 15486, 15564, 15633, 15669, 15728, 15746, 15775, 15843, 15860, 15887, 15904, 15931, 15939, 15944, 16025, 16053, 16062, 16086, 16122, 16150, 16355, 16834, 17840, 19318, 20786, 20786]
```

2026-11-30 15,414 → 2026-12-29 20,786（+5,372）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5ded5ee333b5` · [字段定义](../../DATASET.md)*
