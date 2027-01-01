# frankzch/ai-news-skill

⭐ 26 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/frankzch/ai-news-skill) · [官网](https://inbrief.info) · 个人维护 · 中文 README

**编码 Agent 内取 AI 新闻的技能：聚合 370+ 来源生成摘要**

面向 Claude Code、Codex、OpenClaw、Antigravity 的 Agent Skill，按 AgentSkills 开放标准以 SKILL.md 描述元数据与指令。数据来源 370+ 个策展条目：AI 实验室官方博客、X 上约 310 位 AI 从业者、Reddit/HN、13 个 YouTube 频道（转写摘要）、Hugging Face 论文与 GitHub Trending，每 2 小时自动刷新。后端数据处理由 InBrief.info 免费提供，访客每类返回前 2 条，注册后前 4 条，会员全量；可用自然语言按类别/来源/时间范围/语言过滤，输出中英文摘要或 JSON。自托管可另用开源 ai-news-brief。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 370+ 策展来源，含约 310 位 X 上的 AI 从业者清单，每 2 小时刷新
- 遵循 AgentSkills 标准，git clone 到对应目录即安装，无需 API key 即可用
- 自然语言控制过滤条件（类别/来源/时间范围/语言/条数）
- 中英文双语摘要，可导出 JSON

## 适用场景

- 在编码 Agent 会话里直接问今天的 AI 新闻生成摘要
- 不刷 X 追踪 AI 从业者的高热度帖子
- 过滤特定来源或时间范围的 Reddit/HN 讨论

## 场景标签

 · 领域:资讯聚合/Agent Skill

## 证据(README 行号)

> L10: Ask your coding agent *"what happened in AI today?"* and get a deduplicated, summarized digest from **370+ curated 
> L87: ### 🔧 AgentSkills Compatible

## 星数曲线

```mermaid
xychart-beta
    title "frankzch/ai-news-skill 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-03 25 → 2027-01-01 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8b58d8a53152` · [字段定义](../../DATASET.md)*
